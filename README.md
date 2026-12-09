# DentSignal — the Twilio chapter

DentSignal has had more than one phone provider. This is the earlier Twilio part of the story, not the whole book. You can read the code; please don't expect a dial tone from the exhibit.

I kept the sanitized voice flows, TwiML, callbacks and number-management code public because “I built an AI receptionist” tells you almost nothing about whether I can work with telephony APIs. Inspecting the actual implementation tells you considerably more.

**Status: sanitized historical extracts.** The current DentSignal application is private; these files aren't a deployable receptionist or proof of today's provider.

## What's on display

- [Voice flow](evidence/twilio_voice_flow.py): outbound call creation, speech gathering, status lookups, and callback wiring.
- [Number provisioning](evidence/twilio_number_provisioning.py): search/purchase/release helpers and webhook configuration.
- [Admin routes](evidence/admin_number_routes.py): the earlier FastAPI-facing number operations.
- [Setup notes](evidence/historical_setup_notes.md): assumptions from that implementation period.
- [Migration notes](evidence/security_and_migration.md): hardening and removal history.

The [evidence map](EVIDENCE_MAP.md) labels what each extract supports and what it doesn't. That's the best place to start rather than treating a filename as proof of an entire deployed system.

## A very short museum timeline

![Historical timeline: Twilio implementation on January 9, 2026; hardening and migration preparation on February 2–9; removal from active private code on March 7.](docs/history.svg)

Those dates describe the older implementation, not what currently answers the phone. The [migration trail](evidence/security_and_migration.md) records the source references. Those commits belong to private, collaborative project history; the public extracts are the material a visitor can actually inspect.

## Check the exhibit without calling anyone

From the repository root, with Python 3.10 or newer:

```bash
python -m py_compile evidence/twilio_voice_flow.py evidence/twilio_number_provisioning.py evidence/admin_number_routes.py
```

This command also works in PowerShell. A successful check exits without output. It compiles the three Python extracts without importing them or contacting Twilio; no provider account or installed Twilio/FastAPI packages are needed for this syntax check.

That is the runnable check this repository offers. The admin routes and provisioning helpers come from different slices of the larger service: their omitted client injection, configuration, authentication, and persistence prevent them from being wired together as a standalone app. The museum has a light switch, not a launch button.

## What the receipts can't prove

The public copy omits credentials, real clinic data, private identifiers, complete dependencies, auth wiring, persistence, and unrelated application code. The extracts are **not standalone or deployable**, and they don't establish today's provider, current architecture, customer outcomes, or uptime. They are sanitized implementation extracts, not call recordings, provider delivery receipts, or customer outcome evidence.

The included CircleCI configuration covers compilation/publication hygiene; its presence doesn't prove a current production voice service. Read [PROVENANCE.md](PROVENANCE.md) and [SECURITY.md](SECURITY.md) before drawing conclusions from the snippets.
