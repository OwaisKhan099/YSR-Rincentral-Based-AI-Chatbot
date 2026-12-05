# YSR Customer Chat Bot

FastAPI + RingCentral customer support bot with a Redis-backed Gmail lookup worker and maintenance cron.

## Render services

Use the same branch for all three services during rollout.

| Service | Start command |
| --- | --- |
| Web bot | `uvicorn rc_gmail_bot.app.main:app --host 0.0.0.0 --port $PORT` |
| Gmail worker | `python gmail_worker.py` |
| Maintenance cron | `python combined_maintenance.py` |

## Rollout checklist

1. Deploy web, Gmail worker, and maintenance cron from the same branch.
2. Confirm web health:
   ```text
   GET /health
   ```
   Expected fields:
   - `redis_healthy: true`
   - `gmail_queue_depth`
   - `gmail_dead_queue_depth`
   - `gmail_worker_heartbeat_age_seconds`
   - `gmail_worker_concurrency`
3. Run the maintenance cron once manually after deploy to ensure the RingCentral subscription.
4. Send one test SMS, then wait for the reply before sending another test.
5. Check Gmail worker logs for:
   - `gmail_worker_concurrency=20`
   - `gmail_search_result`
   - `gmail_worker_job_succeeded`

## Admin endpoints

All admin endpoints require:

```http
x-admin-key: <ADMIN_API_KEY>
```

Useful endpoints:

- `GET /admin/ops` - queue depth, worker heartbeat, dead jobs, active state counts, key metrics
- `GET /debug/state?phone=<phone>` - conversation state and recent transcript
- `GET /admin/review/{conv_key}` - handoff review item
- `GET /admin/metrics` - bot counters

## Recommended production environment

Start from `.env.example`.

Important defaults:

```env
GMAIL_WORKER_CONCURRENCY=20
GMAIL_PHONE_LOOKUP_TIMEOUT_SECONDS=60
RENTAL_CACHE_TTL_SECONDS=14400
OUTBOUND_SMS_DEDUPE_SECONDS=120
RESERVATION_TIMEZONE=America/Chicago
AWAITING_ID_REMINDER_DELAY_SECONDS=180
AWAITING_ID_HANDOFF_DELAY_SECONDS=900
HUMAN_TAKEOVER_TTL_HOURS=4
SPOT_TAKEN_EARLY_WINDOW_HOURS=3
RC_REQUIRE_WEBHOOK_SIGNATURE=false
RC_POLL_FALLBACK_ENABLED=true
RC_POLL_OUTBOUND_FALLBACK_ENABLED=false
RC_POLL_LOOKBACK_SECONDS=600
RC_POLL_MAX_RECORDS=25
MISSED_CALL_FOLLOWUP_ENABLED=true
MISSED_CALL_KEEPALIVE_ENABLED=false
MISSED_CALL_KEEPALIVE_INTERVAL_SECONDS=45
MISSED_CALL_LOOKBACK_SECONDS=600
MISSED_CALL_MAX_RECORDS=25
MISSED_CALL_FOLLOWUP_TTL_SECONDS=3600
MISSED_CALL_RESULTS=missed,abandoned,no answer,voicemail,sent to voicemail
```

Only set `RC_REQUIRE_WEBHOOK_SIGNATURE=true` after confirming RingCentral sends the expected HMAC signature header.

## Live test scripts

### Greeting / phone lookup

Customer:

```text
Hi
```

Expected:

- If active reservation is found by phone, bot sends reservation confirmation.
- If no active phone match, bot asks for Rental ID.

### Rental ID lookup

Customer:

```text
124803105
```

Expected:

- Bot confirms reservation details if Gmail finds the Rental ID.

### Directions

After confirmation, customer:

```text
1
```

Expected:

- Bot sends directions/details link and GPS if available.

### Spot taken

Customer:

```text
Someone is in my spot
```

Expected:

- Bot asks for a photo using the approved spot-taken template.

### Human escalation

Customer:

```text
Call me now
```

Expected:

- Bot routes to human takeover.

## Shadow box

A separate Linux machine can run this code against real texts without sending any SMS. See `SHADOW_BOX.md`. Start and stop with `scripts/shadow/box.sh`. The HTTP guard blocks every RingCentral write, including `POST .../message-store/sms`.

## Operational notes

- Avoid testing while Render is actively redeploying; RingCentral may retry webhooks later.
- The maintenance cron includes a RingCentral polling fallback. If a webhook is delayed or missed, the cron checks recent inbound SMS and posts candidates through the same webhook path; Redis dedupe prevents duplicate bot replies.
- Keep outbound polling disabled unless you specifically need it. In normal operation, manual outbound agent detection should come from RingCentral outbound webhook events; polling old outbound messages can confuse bot-sent messages with agent messages after test resets.
- The maintenance cron can also send a missed-call SMS follow-up. It only sends one follow-up per caller within the configured cooldown and then enqueues the normal reservation lookup. RingCentral reports no-voicemail hang-ups as `Abandoned` (not `Missed`), so `MISSED_CALL_RESULTS` must include `abandoned`. Web/uvicorn missed-call polling is controlled by `MISSED_CALL_KEEPALIVE_ENABLED` (default `false`; cron handles follow-up). Set the maintenance cron to `*/1 * * * *` for best results.
- If `gmail_queue_depth` grows, reduce customer test bursts or increase worker capacity carefully.
- If `gmail_dead_queue_depth` is greater than zero, inspect `GET /admin/ops`.
- If `gmail_worker_heartbeat_age_seconds` is missing or above 120 seconds, redeploy/check the Gmail worker.

## Commands
- Command to send message on staging server:
   python scripts/dev_tools.py send --base https://ysr-customer-chat-bot-test.onrender.com --secret "STAGING_SECRET" --from +17084750760 --text "Hi"

- Command to send message on local server:
   scripts/dev_tools.py send --base http://localhost:8000 --secret local-dev-webhook-secret --from +17084750760 --text "Hi"           

   - to clean staging server:
   Invoke-RestMethod -Method Post `
  -Uri "https://ysr-customer-chat-bot-test.onrender.com/admin/conversation/clear" `
  -Headers @{ "X-Admin-Key" = "local-dev-key"; "Content-Type" = "application/json" } `
  -Body (@{ phone = "+17084750760" } | ConvertTo-Json)