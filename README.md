# PQWERAI Wallet — downloads

The Windows wallet for the **PQWERAI public testnet, chain 20778** (live since 27 November 2026).
Testnet only: tPQAI and tQAI have no monetary value.

## Latest release

**[PQWERAI Wallet 0.9.0](https://github.com/peppez07/pqwerai-wallet-releases/releases/tag/v0.9.0)** — published
28 November 2026.

- Windows x64 MSI installer and portable ZIP, plus the command-line wallet for Linux x64.
- Bundles the native Windows PQWERAI Core node `a679d60a1`, pinned by SHA-256; every protocol rule is bound in the
  chain 20778 genesis, so the node needs no fork flags.
- Smartnode & GhostShield hub: run a Smartnode, manage GhostShield collateral, sponsor wallets and accept sponsorship
  offers. GhostTurbo status is always shown as provisional, never as final.

Quick install (PowerShell): see [pqwerai.com/downloads](https://pqwerai.com/downloads/).

## Verify your download

Every release lists the SHA-256 of each file in `SHA256SUMS`. Check the file you downloaded before running it:

```powershell
Get-FileHash .\PQWERAI-Wallet-0.9.0-win-x64.msi -Algorithm SHA256
```

The installer is not code-signed yet, so Windows SmartScreen may warn you before it runs.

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
