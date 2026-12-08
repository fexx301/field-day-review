# Field-day review

**Telegraph Hackathon Season II, Apps entry.** Did a past day's spraying, harvest or frost-sensitive window hold? Field-day review buys the recorded weather through Telegraph's ranked route (WEATHER_FORECAST_VERIFY_GENERAL), applies a published rule (spraying and harvest need under 1 mm of rain; frost-sensitive work needs the low above 0 °C) and shows the verdict with the miner, receipt and delivery record.

- Live: <https://oathcastcourt.duckdns.org/field-day> (no wallet needed) · public ledger: <https://oathcastcourt.duckdns.org/field-day/api/ledger>
- Tutorial: [docs/field-day.md](docs/field-day.md)
- Code: `payment-canary/src/field-day.ts`, `payment-canary/src/field-day-page.ts`, `payment-canary/src/escrow.ts`
- Demo: <https://youtu.be/Ubb2nVwGbY4>

This repository is a standalone copy of [fexx301/oathcast](https://github.com/fexx301/oathcast), where OathCast's apps and miners are developed together; it carries the full history. Related apps, each with its own repository: [Field-day Settle](https://github.com/fexx301/field-day-settle), [Field-day Watch](https://github.com/fexx301/field-day-watch), [Gold Rush](https://github.com/fexx301/oathcast).

---

## About this repository

This repository is a full copy of [fexx301/oathcast](https://github.com/fexx301/oathcast), so it also contains
OathCast's Miners and other apps. For this app you only need:

- `payment-canary/src/field-day.ts` (the app and its paid Telegraph call), `field-day-page.ts` (the page), `escrow.ts` (the Sepolia escrow client)
- `docs/field-day.md` (tutorial) and `artifacts/field-day/` (ledger and saved delivery records)

Run the app's checks (Node 22.5 or later):

```bash
cd payment-canary
npm ci
npm run check   # type-check and the full test suite
```

OathCast's Miners (64173–64176), their evidence and the project history are described in the
[oathcast README](https://github.com/fexx301/oathcast#readme).
