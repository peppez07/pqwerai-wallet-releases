# PQWERAI Wallet — downloads

The Windows wallet for the **PQWERAI public testnet, chain 20778** (live since 27 November 2026).
Testnet only: tPQAI and tQAI have no monetary value.

## Latest release

**[PQWERAI Wallet 0.10.10](https://github.com/peppez07/pqwerai-wallet-releases/releases/tag/v0.10.10)** is an unsigned Windows x64 testnet pre-release published 16 December 2026.

Open **Ghost features** in either menu mode to check the connected node, review sponsorships or open the mining, AI and health tools. The GhostQuantum preview provides fee estimates and test asset balance checks.

New Windows profiles use two experimental GhostFlow workers with GhostTurbo scheduling. A saved worker count of zero keeps serial execution. Use **Enable both locally** or **Use serial mode** to change the next local node start.

Open **AI Sharing & Pools** to find models, create a pool from an installed model or local GGUF, and check provider availability. The Full edition includes optional node, mining and AI sharing features.

| Download | Use |
|---|---|
| [Windows installer (MSI)](https://github.com/peppez07/pqwerai-wallet-releases/releases/download/v0.10.10/PQWERAI-Wallet-Full-0.10.10-win-x64.msi) | Install the Full wallet for your Windows account. |
| [Portable ZIP](https://github.com/peppez07/pqwerai-wallet-releases/releases/download/v0.10.10/PQWERAI-Wallet-Full-0.10.10-win-x64-portable.zip) | Extract to a fresh folder. Portable data lives beside the program in its own wallet-data folder. |
| [SHA256SUMS](https://github.com/peppez07/pqwerai-wallet-releases/releases/download/v0.10.10/SHA256SUMS) | Check the download before running it. |

**Upgrading?** Back up your recovery phrase offline first. Upgrading has not been tested on a separate PC. Read the release notes for known limits.

## Verify your download

Every release lists the SHA-256 of each file in `SHA256SUMS`. Check the file you downloaded before running it:

```powershell
Get-FileHash .\PQWERAI-Wallet-Full-0.10.10-win-x64.msi -Algorithm SHA256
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
