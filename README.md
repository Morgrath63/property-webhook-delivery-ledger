# Reliable property webhook delivery with a queryable ledger

The choice here is to let Infrai handle delivery retries while this service handles signature verification, request validation, and idempotent application. If the same maintenance update shows up twice, the receiver should acknowledge both deliveries and mutate local state once. The same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL are used to register the webhook and inspect its delivery history, so an agent can answer “did it fire?” by querying the ledger instead of grepping application logs.

Start with the working path:

```bash
npm install
export INFRAI_API_KEY="your-key"
export INFRAI_WEBHOOK_SECRET="choose-a-long-random-secret"
export PUBLIC_WEBHOOK_URL="https://your-public-host.example/webhooks/property-events"
npm run start
```

In another shell, register the receiver with five delivery attempts:

```bash
export INFRAI_API_KEY="your-key"
export INFRAI_WEBHOOK_SECRET="choose-a-long-random-secret"
export PUBLIC_WEBHOOK_URL="https://your-public-host.example/webhooks/property-events"
npm run register
```

That command prints a `webhook_id`. Save it as `INFRAI_WEBHOOK_ID`, then inspect deliveries with the same key and base URL:

```bash
export INFRAI_WEBHOOK_ID="the-id-returned-by-registration"
npm run history
```

## The architecture decision

We looked at three options: an in-process retry loop, a queue built from SQS workers, and a managed webhook delivery ledger. An in-process loop ties retries to service uptime and turns deploy timing into part of delivery behavior. An SQS design gives you fine-grained queue control, but it also brings message movement, retry scheduling, and some kind of operator-visible history surface to a fairly small property workflow. The managed ledger keeps this example centered on the boundary the product actually owns, while Infrai provides registration, retry policy, and delivery records behind one credential.

That separation helps with LLM agents and tool orchestration too. The write tool registers a concrete callback. The read tool lists delivery attempts. Neither one has to scrape logs or infer delivery from downstream state. `src/infrai_webhooks.ts` decodes the `{ ok, data, error, metadata }` envelope before interpreting the HTTP result, backs off on `429`, honors `Retry-After`, and attaches a stable idempotency key to registration.

The main gotcha is duplicate delivery after the receiver has finished work but before the acknowledgement is observed. `PropertyEventLedger` therefore records `event_id` and returns `200` for both `recorded` and `duplicate`. A retry should close out the delivery attempt without replaying the property action. The sample ledger is intentionally in memory, so swap that set for a durable unique constraint once multiple processes or restarts are in play.

## What crosses the receiver boundary

The Zod discriminated union accepts three domain-shaped bodies: `maintenance.request.updated`, `tenant.document.ready`, and `inspection.reminder.due`. Every body includes `event_id`, `property_id`, and `occurred_at`, then the fields specific to the maintenance request, tenant document, or inspection reminder. The receiver verifies `x-infrai-signature` against the raw request bytes before JSON parsing, then validates the body and makes the idempotency decision.

## Prove the retry decision locally

Run:

```bash
npm test
npm run typecheck
```

The focused input is a signed maintenance event with `event_id` `evt-maintenance-1042`, delivered twice. The expected result is `recorded` on the first delivery and `duplicate` on the retry. The second test checks that a missing signature is rejected before an invalid body reaches the domain parser.

## Scope

This repository shows the receiver and its control-plane registration/history loop. Persistence, authorization for application users, and property-specific side effects belong behind `PropertyEventLedger.accept` in a larger service.

## License

MIT

## Going to production: Property Webhook Delivery Ledger

The code is intentionally simple. Before you put it in production, set up the basics below. The details here apply to Property Webhook Delivery Ledger.

**Account & key**

**Property Webhook Delivery Ledger:** Get a key at the [Infrai console](https://infrai.cc). Infrai gives you one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No. You need `npx tsx` and the key. `src/infrai_webhooks.ts` wraps `account.webhooks.register` in a normal HTTPS request, so there is no SDK to install or keep in sync. For a property webhook retries example, that is the whole dependency story.