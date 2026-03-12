# Mirror Frame Protocol (MFP) Specification

**Official protocol specification and design documentation for MFP**

MFP is a symmetric frame envelope protocol for secure, peer-to-peer communication between autonomous agents. This repository contains the complete protocol specification, design rationale, and threat model.

## Documents

- [**spec.md**](spec.md) — Complete protocol specification
- [**abstract.md**](abstract.md) — Protocol overview and design philosophy
- [**runtime-interface.md**](runtime-interface.md) — Runtime API and integration patterns
- [**agent-lifecycle.md**](agent-lifecycle.md) — Agent lifecycle management
- [**federation.md**](federation.md) — Federation transport and bilateral channels
- [**threat-model.md**](threat-model.md) — Security analysis and threat modeling

## Protocol Features

- **Symmetric design** — no client/server distinction, all agents are peers
- **End-to-end encryption** — ChaCha20-Poly1305 AEAD with X25519 key exchange
- **Federation-ready** — bilateral channels, recovery protocols
- **Minimal API** — bind, send, receive lifecycle

## Implementations

- **Python:** [MFP](https://github.com/Madahub-dev/MFP) — Production-ready Python implementation (`pymfp` on PyPI)

## Contributing

To propose changes to the protocol specification:

1. Open an issue describing the problem and proposed solution
2. Create a pull request with detailed rationale
3. Protocol changes require discussion and consensus

## License

Apache License 2.0 — see [LICENSE](LICENSE) for details.

## Credits

**MFP Specification** — authored by Akil Abderrahim and Claude Sonnet 4.5
