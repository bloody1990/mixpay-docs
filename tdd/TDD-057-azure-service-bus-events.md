# TDD-057: Azure Service Bus event mesh

| field | value |
|-------|-------|
| **status** | implemented (dual-write with HTTP) |
| **owner** | @kristjan |
| **repos** | mixpay-messaging, all service repos |

---

## problem

Transfer lifecycle fan-out required N synchronous HTTP calls from payments-api (ledger, notifications, compliance, exports). Admin suspend duplicated audit paths. No retry/DLQ for webhook side effects.

---

## design

### sync vs async

| pattern | when |
|---------|------|
| HTTP internal REST | request/response: pricing lookup, ledger post (until worker mature), connector routing |
| Azure Service Bus topics | fan-out: transfer.*, client.*, conversion.* |
| Azure Service Bus queues | single consumer: export jobs, webhook dispatch retries |

### abstraction

`IMixPayEventBus` in **mixpay-messaging** (dotnet). Local facades in payments-api / admin-api. Python `mixpay_messaging.bus`, Go `messaging.AzureBus`.

### local dev

`servicebus-emulator` container + `servicebus-emulator-config.json` provisions topics/subscriptions.

### dual-write period

TDD-040 audit pipeline still accepts HTTP `POST /v1/exports/audit` **and** `mixpay.audit` topic until Q3 2026 cutover.

---

## event catalog

See mixpay-messaging/contracts/events.md

---

_authors: @kristjan @anu_
