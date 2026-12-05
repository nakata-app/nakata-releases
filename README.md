# Nakata Releases

Official signed binary releases for **Nakata** (local-first AI coding CLI & native Tauri desktop studio).

> **Closed-Source Binaries, Open Verification:** Nakata's CLI and Desktop applications are proprietary closed-source software distributed under a **Free Forever single-agent BYOK** model (bring your own OpenAI, Anthropic, DeepSeek, or local Ollama key; zero account required; zero cloud VM hosting). This repository contains **release metadata and binaries only** (zero source code). For our open, auditable Harbor 0.27.0 / Terminal-Bench 2.1 benchmark harness and validators, see [`nakata-app/nakata-bench`](https://github.com/nakata-app/nakata-bench).

## Latest Release: `v0.1.34` (macOS Apple Silicon)

| Platform | Download | Size | SHA-256 | Signing / Notarization |
|---|---|---:|---|---|
| **macOS (Apple Silicon, arm64)** | [`Nakata_0.1.34_aarch64.dmg`](https://github.com/nakata-app/nakata-releases/releases/latest/download/Nakata_0.1.34_aarch64.dmg) | 56,781,996 bytes | `8f59cf006c8f37f203b2d1ceaca0edd411e749182e9ee9e9d3697250c67fa8a7` | Developer ID Signed + Apple Notarized (`2c517aef-a37a-400d-9c12-b50938f006d0`) + Stapled |

### Quick Install (macOS Apple Silicon)

**Option 1: Homebrew Cask**
```bash
brew tap nakata-app/tap
brew trust nakata-app/tap   # required once on Homebrew 7+ for third-party taps
brew install --cask nakata
```

**Option 2: Direct DMG Download**
1. Download [`Nakata_0.1.34_aarch64.dmg`](https://github.com/nakata-app/nakata-releases/releases/latest/download/Nakata_0.1.34_aarch64.dmg).
2. Optional integrity & Gatekeeper verification:
   ```bash
   shasum -a 256 Nakata_0.1.34_aarch64.dmg
   # Expected: 8f59cf006c8f37f203b2d1ceaca0edd411e749182e9ee9e9d3697250c67fa8a7
   spctl --assess -vvv --type open --context context:primary-signature Nakata_0.1.34_aarch64.dmg
   ```
3. Open the `.dmg`, drag **Nakata.app** to **Applications**, and launch directly (no Gatekeeper workaround needed).
4. Pick a local workspace and configure your own API key (OpenAI, Anthropic, DeepSeek) or local Ollama with no account required.

## License

All released binaries are proprietary closed-source software. Redistribution without authorization is prohibited. Free Forever single-agent BYOK usage is permitted for local development; optional offline Ed25519 Pro licenses unlock multi-agent orchestration and desktop automation capabilities.
