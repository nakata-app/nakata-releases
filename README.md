# Nakata Releases

Official signed binary releases for **Nakata** (local-first AI coding CLI & native Tauri desktop studio).

> **Open Source (Apache-2.0):** Nakata's source code is published under the Apache-2.0 license at [`nakata-app/nakata`](https://github.com/nakata-app/nakata) (with Wire peer messaging at [`nakata-app/wire`](https://github.com/nakata-app/wire)). This repository hosts **official Developer ID signed and Apple-notarized prebuilt binary releases and SHA-256 verification metadata** (free forever with your own OpenAI, Anthropic, DeepSeek, OpenRouter key or local Ollama; zero account required). For our open, auditable Harbor 0.27.0 / Terminal-Bench 2.1 benchmark harness and validators, see [`nakata-app/nakata-bench`](https://github.com/nakata-app/nakata-bench).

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

Nakata is licensed under the [Apache License 2.0](https://github.com/nakata-app/nakata/blob/main/LICENSE). Prebuilt macOS releases hosted here are Developer ID signed and Apple notarized for direct Gatekeeper verification.
