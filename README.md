# PQWERAI Wallet — downloads

The Windows wallet for the **PQWERAI public testnet, chain 20778** (live since 27 November 2026).
Testnet only: tPQAI and tQAI have no monetary value.

## Latest release

**[PQWERAI Wallet 0.10.1](https://github.com/peppez07/pqwerai-wallet-releases/releases/tag/v0.10.1)** — testnet
pre-release, published 4 December 2026.

| File | For |
|---|---|
| `PQWERAI-Wallet-Full-0.10.1-win-x64.msi` | Windows: the wallet with optional node, mining and AI sharing. Use this one if you have the node or AI sharing, which includes everyone on 0.9.4. |
| `PQWERAI-Wallet-0.10.1-win-x64.msi` | Windows: the wallet only, for a new installation |
| `pqwerai-wallet-cli-0.10.1-linux-x64.tar.gz` | Linux: command line only |

**Upgrading?** Write down your recovery phrase first. Upgrading has not been tested on a separate PC yet.

Download the files from the release page, which also lists the known limits.

## Verify your download

Every release lists the SHA-256 of each file in `SHA256SUMS`. Check the file you downloaded before running it:

```powershell
Get-FileHash .\PQWERAI-Wallet-Full-0.10.1-win-x64.msi -Algorithm SHA256
```

The files are not code-signed yet, so Windows SmartScreen may warn you and Smart App Control may block the wallet.
Please do not turn off Windows security features to run it.

## Network

| | |
|---|---|
| Chain ID | 20778 (`0x512a`) |
| Genesis | `0xe7c41635510f505a98776ca3a198730e0cc120cd10039069006be334f41f3db6` |
| Public RPC | `https://rpc-testnet.pqwerai.com` |
| Explorer | [explorer.pqwerai.com](https://explorer.pqwerai.com) |
| Documentation | [docs.pqwerai.com](https://docs.pqwerai.com/) |

The wallet checks the chain ID and genesis hash before it shows any data.

## Source and licences

Each release includes the corresponding source of the bundled Core (GPL-3.0 / LGPL-3.0). Third-party notices are in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
