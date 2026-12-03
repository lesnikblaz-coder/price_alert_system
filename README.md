# Price Alert System

A FastAPI backend for monitoring stock-price thresholds. Create an alert over HTTP, let a scheduled worker evaluate Finnhub quotes, and receive trigger events on an authenticated WebSocket.

**Python 3.12 · FastAPI · Celery · Redis 8 · PostgreSQL 16 · SQLAlchemy · Alembic**

## How an alert flows through the system

```mermaid
flowchart LR
    Client -->|Create or manage alerts| API[FastAPI]
    API -->|Persist alerts| DB[(PostgreSQL)]
    API -->|Look up a quote| Quotes[Finnhub]
    Beat[Celery Beat] -->|Schedule every 60 seconds| Queue[(Redis broker)]
    Queue --> Worker[Celery worker]
    Worker -->|Load active alerts and save triggers| DB
    Worker -->|Fetch each distinct symbol| Quotes
    Worker -->|Publish to a user channel| PubSub[Redis Pub/Sub]
    PubSub --> WS[Authenticated WebSocket]
    WS --> Client
```

- **Alert lifecycle.** Alerts start as `active`. A match records `triggered` and a timestamp in PostgreSQL. The HTTP API can also mark an alert `cancelled`. Only active alerts are polled.
- **Thresholds and crossings.** `above` and `below` use strict comparisons with the current quote. `crosses_above` requires a prior quote at or below the target and a current quote above it. `crosses_below` mirrors that rule. A crossing requires a previous sample.
- **Background polling.** Celery Beat schedules a check every 60 seconds. The worker fetches one quote per distinct symbol in the batch and skips symbols whose quote lookup fails. Redis is used for task transport, results, previous-price storage, and notification fan-out.
- **User-scoped delivery.** HTTP alert queries use the current user's ID. The WebSocket decodes the JWT and subscribes to that user's Redis channel. Pub/Sub delivers events to connected subscribers, and the alert endpoint exposes persisted status.

### Worker behavior in this revision

The [worker service](app/services/alert_worker_service.py) references `enums.RedisTTL.value` when writing the previous price. This raises an error because `value` belongs to the enum member. The worker can commit and publish a threshold match before reaching the error, but the poll then stops. To try repeat polling locally, change that expression to `enums.RedisTTL.LAST_PRICE.value` (300 seconds). The write runs inside the per-alert loop, so a later alert for the same symbol can read the current quote as its previous sample.

## Run locally

Requires Docker with Compose and a Finnhub API key.

```bash
git clone https://github.com/lesnikblaz-coder/price_alert_system.git
cd price_alert_system
```

Create `.env` at the repository root. Replace the signing secret and Finnhub key with your own values.

```dotenv
DB_USER=alerts
DB_PASSWORD=alerts_dev_password
DB_HOST=postgres
DB_HOST_POSTGRES=postgres
DB_PORT=5432
DB_NAME=price_alerts
SECRET_KEY=replace-with-a-long-random-secret
FHUB_API_KEY=replace-with-your-finnhub-key
REDIS_URL=redis://redis:6379
ALEMBIC_SYNC_DB_URL=postgresql+psycopg2://alerts:alerts_dev_password@postgres:5432/price_alerts
ALEMBIC_SYNC_DB_URL_POSTGRES=postgresql+psycopg2://alerts:alerts_dev_password@postgres:5432/price_alerts
```

The API and worker use `DB_HOST_POSTGRES` for async PostgreSQL access. Alembic reads `ALEMBIC_SYNC_DB_URL_POSTGRES`. Both companion settings, `DB_HOST` and `ALEMBIC_SYNC_DB_URL`, are required by the settings model. Keep the Compose Redis hostname `redis` because Celery's broker and result-backend URLs are set in code. JWT signing defaults to `HS256` with a 15-minute lifetime. Override those defaults with `ALGORITHM` and `ACCESS_TOKEN_EXPIRE_MINUTES` if needed.

```bash
docker compose up -d --wait postgres redis
docker compose run --rm --build app alembic upgrade head
docker compose up -d --build app worker beat
docker compose logs -f worker beat
```

Open [Swagger UI](http://localhost:8000/docs) or [ReDoc](http://localhost:8000/redoc). `GET /` returns `{"status":"ok"}`.

## API

Register or log in with JSON containing `email` and `password` (at least eight characters). Send the returned `access_token` as `Authorization: Bearer <token>` for protected HTTP requests. In Swagger UI, **Authorize** uses the form login route with your email in the username field.

| Method | Path | Behavior |
| --- | --- | --- |
| POST | `/auth/register` | Create an account and return an access token. |
| POST | `/auth/login` | Exchange JSON credentials for an access token. |
| POST | `/auth/token` | Exchange OAuth2 form credentials for an access token. |
| GET | `/users` | List users with an administrator token. |
| POST | `/price` | Fetch a Finnhub quote using a JSON `symbol` field. |
| GET, POST | `/alerts` | List your alerts or create an alert. |
| GET, PUT | `/alerts/{alert_id}` | Read or cancel an alert you own. The cancellation takes no request body. |
| WebSocket | `/ws?token=<access_token>` | Subscribe to trigger events for the token's user. |

### Try it in Swagger UI

1. Register, then authorize with the same credentials.
2. Send `{"symbol":"AAPL"}` to `POST /price`. Use the returned quote to choose a target that the next sample is likely to match.
3. Connect with a WebSocket client to `ws://localhost:8000/ws?token=<access_token>` before creating the alert. The connection stays open for events.
4. Send a body like the one below to `POST /alerts`. Watch the socket and check the alert's ID with `GET /alerts/{alert_id}`. The target below is illustrative.

```json
{
  "symbol": "AAPL",
  "condition": "above",
  "target_price": "100.00"
}
```

Trigger events contain `alert_id`, `user_id`, `symbol`, `condition`, `target_price`, and `current_price`. Prices in the event payload are decimal strings.

## Tests

The evaluator suite exercises strict threshold comparisons, crossings in both directions, and behavior when a previous sample is missing. It uses mock alert objects and needs neither a live quote nor a running database. The requirements file does not bundle pytest, so install it in the ephemeral test container.

```bash
docker compose run --rm --build --no-deps app sh -c "python -m pip install pytest && python -m pytest -q tests"
```

The evaluator lives in [`app/services/alert_evaluator.py`](app/services/alert_evaluator.py), the scheduled task in [`app/workers/`](app/workers/), and the WebSocket consumer in [`app/websockets/router.py`](app/websockets/router.py).
