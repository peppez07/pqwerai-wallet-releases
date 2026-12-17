# PQWERAI Wallet — downloads

The Windows wallet for the **PQWERAI public testnet, chain 20778** (live since 27 November 2026).
Testnet only: tPQAI and tQAI have no monetary value.

## Latest release

**[PQWERAI Wallet 0.10.14](https://github.com/peppez07/pqwerai-wallet-releases/releases/tag/v0.10.14)** is an unsigned Windows x64 testnet pre-release published 17 December 2026.

Open **Ghost features** in either menu mode to check the connected node, review sponsorships or open the mining, AI and health tools. The GhostQuantum preview provides fee estimates and test asset balance checks.

New Windows profiles start the node with two parallel workers (experimental). The node runs the same work again one by one and compares the results. If you saved serial mode, it stays serial. Use **Enable experimental parallel mode** or **Use serial mode** on the Ghost features page to change the next local node start.

**Running a Smartnode?** *Smartnode & GhostShield > Run a Smartnode*, step 2, enrolls a brand-new signing key or starts a key that is already set up. The wallet switches your node to serial mode for it and tells you when the signer stops. Never run one key in two places.

Open **AI Sharing & Pools** to find models, create a pool from an installed model or local GGUF, and check provider availability. The Full edition includes optional node, mining and AI sharing features.

| Download | Use |
|---|---|
| [Windows installer (MSI)](https://github.com/peppez07/pqwerai-wallet-releases/releases/download/v0.10.14/PQWERAI-Wallet-Full-0.10.14-win-x64.msi) | Install the Full wallet for your Windows account. |
| [Portable ZIP](https://github.com/peppez07/pqwerai-wallet-releases/releases/download/v0.10.14/PQWERAI-Wallet-Full-0.10.14-win-x64-portable.zip) | Extract to a fresh folder. Portable data lives beside the program in its own wallet-data folder. |
| [SHA256SUMS](https://github.com/peppez07/pqwerai-wallet-releases/releases/download/v0.10.14/SHA256SUMS) | Check the download before running it. |

**Upgrading?** Back up your recovery phrase offline first. If you already use the node in the wallet, open **Node** and choose **Set up and start my node** once after the upgrade. This installs the new node and keeps your chain data and keys. Upgrading has not been tested on a separate PC. Read the release notes for known limits.

## Verify your download

Every release lists the SHA-256 of each file in `SHA256SUMS`. Check the file you downloaded before running it:

```powershell
Get-FileHash .\PQWERAI-Wallet-Full-0.10.14-win-x64.msi -Algorithm SHA256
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
