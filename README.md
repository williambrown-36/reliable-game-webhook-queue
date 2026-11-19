# Reliable game webhook delivery

```bash
npm install
npm test
```

This focused test pushes one moderation event through both delivery outcomes. A `204` response should ack `msg-42`; a non-success response should return `retry` and keep the message unacked.

## Run the path

Infrai keeps the queue behind a single `INFRAI_API_KEY`; that same key also covers storage and cron once the game backend grows past this worker. In this example, one small API surface is enough for publish, consume, and ack.

```bash
export INFRAI_API_KEY=your_key
export WEBHOOK_URL=https://your-game.example/webhooks/events
npm run dev
```

In another terminal, submit a player-generated asset:

```bash
curl -i http://localhost:3000/events \
  -H 'Content-Type: application/json' \
  -d '{"event_id":"evt-42","kind":"asset.created","player_id":"player-7","asset_id":"map-9","asset_type":"map"}'
```

Expected ingress result:

```json
{"accepted":true,"event_id":"evt-42"}
```

Then consume and deliver the queued event:

```bash
npm run worker
```

Expected result after the destination returns `2xx`:

```json
{"consumed":1,"acked":1}
```

## Delivery rule

`webhook_ingress.ts` validates asset, live-event, and moderation payloads with zod. The event ID is used as the publish idempotency key, so a retried ingress request resolves to the same write.

`delivery_worker.ts` gives each consumed message a 30-second visibility window. It only acknowledges an accepted webhook response. Any other destination response stays unacked and becomes eligible for a later worker run. The event ID is also forwarded to the destination in `X-Game-Event-Id`, where it can protect downstream processing.

The client unwraps Infrai's `{ok, data, error, metadata}` envelope before checking the HTTP status. It surfaces business rejections with their status and backs off on `429`, honoring `Retry-After` when present.

The main gotcha is ack timing: if you ack before the destination accepts the request, a process exit can drop that delivery.

## Operational boundary

Run the worker on a schedule that matches the game's delivery target. This repository does one bounded consume pass per invocation; process supervision, metrics export, and destination authentication belong in the host service.

## License

MIT

## Production notes: Reliable Game Webhook Queue

The flow above is the happy path. For production, use this checklist. The details below apply to Reliable Game Webhook Queue.

**Account & key**

**Reliable Game Webhook Queue:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK required for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Reliable Game Webhook Queue: Scheduled / background work**
- **Reliable Game Webhook Queue:** Server-side jobs continue running and **consuming credit**. Monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Reliable Game Webhook Queue:** Keep handlers idempotent and rely on the queue's ack/retry behavior so a redelivery does not double-process.