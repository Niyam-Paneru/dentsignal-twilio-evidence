# DentSignal · the Twilio integration

A public selection of code from DentSignal’s earlier Twilio integration. Follow an outbound call through the voice flow, or inspect how the application managed phone numbers. This repository is a historical source exhibit. The full service is private.

## Read one call path

1. Open the [voice flow](evidence/twilio_voice_flow.py) for outbound call creation, speech gathering and status callbacks.
2. Compare the [number provisioning helpers](evidence/twilio_number_provisioning.py) with the [admin routes](evidence/admin_number_routes.py).
3. Use the [evidence map](EVIDENCE_MAP.md) to see which pieces are public and where the private application used to fit.

## Check the exhibit without calling anyone

With Git and Python 3.10+, clone the repository. From its root, compile the three extracts.

```sh
git clone https://github.com/Niyam-Paneru/dentsignal-twilio-evidence.git
cd dentsignal-twilio-evidence
python -m compileall -q evidence
```

Success is quiet. This checks Python syntax without importing the extracts, installing Twilio or placing a call. The files come from different slices of the larger service. Client injection, configuration, authentication and persistence lived elsewhere.

## When this code was used

The [timeline](docs/history.svg) and [migration notes](evidence/security_and_migration.md) trace the January 2026 implementation, February hardening work and March removal from the private active code. The public extracts show implementation choices. They do not establish current provider usage, customer outcomes or uptime.

[Historical setup](evidence/historical_setup_notes.md) · [Provenance](PROVENANCE.md) · [Security notes](SECURITY.md)
