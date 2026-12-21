# Anubis Bot Open-Source Verification

Anubis Bot is an independent third-party automation tool, not affiliated with Anubis official.

Repository: https://github.com/orange13149/anubis-guide-bot-opensource  
Search keyword on GitHub: `anubis-guide-bot-opensource`

## Open-Source Components (Publicly Verifiable)
- `local_key_security.py`: Local private key format validation, public address derivation, and local transaction signing reference implementation. Zero network imports; zero private key upload, backup, or remote read code.
- `AnubisBotReceiver.sol`: Lightweight payment receiver contract. `immutable TREASURY` is fixed at deployment to an offline cold wallet; no owner, non-upgradeable, no withdrawal/pause/admin functions; user payments go directly to `TREASURY` in one step.
- `AnubisBotForwarder.sol`: Optional CREATE2 per-order forwarding contract that can only flush tokens to the immutable `TREASURY` address.

## Closed-Source Components (Not Included)
- Core execution timing, low-latency concurrent broadcast logic, and RPC node parameters remain closed-source.
