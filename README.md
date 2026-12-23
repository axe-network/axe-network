![Axe Wallet self-custody profile](assets/axe-wallet-self-custody-profile-banner.png)

# Axe Wallet

Self-custodial desktop wallet for the AXE network, with official downloads and practical guides.

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


## What Axe Wallet does

Axe Wallet puts the keys for your AXE coins on your own computer. You create a wallet from a 12-word BIP39 seed phrase, encrypt the wallet file with an optional passphrase, and send or receive AXE without an account with a custodian. The desktop app runs on Windows, macOS and Linux and shows peer connections, wallet lock state and sync progress in the status bar.

The wallet includes manual Coin Control, Tor and SOCKS5 proxy settings, encrypted wallet backup and offline cold storage. PrivateSend adds opt-in mixing through masternodes for users who need more privacy than the public ledger gives. A built-in atomic swap trades AXE for BTC or USDT without a third-party exchange account, and the Masternodes tab shows collateral, PoSe score and payout details for node operators. The project publishes the source code under the MIT licence and provides step-by-step guides for setup, recovery, security, swaps and masternodes. A new user can install the app, write the seed phrase and send a first payment by following the linked guides in order. Node operators can manage collateral and status from the Masternodes tab, while two Linux tools cover daemon management and P2Pool mining.

## Guides by need

Pick the row that matches what you need now. The repository column opens the hub or tool, and the start column opens one article or README. Every row leads to account-owned pages on GitHub, and every download comes from the main release page. Each hub README lists its full article set by task, so you can start with the row above and continue to related pages without searching the account.

| Need | Repository | Start with |
| --- | --- | --- |
| Download and install | [axe-core-wallet](https://github.com/axe-network/axe-core-wallet) | [Axe Wallet download guide](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-download-guide.md) |
| Wallet setup and recovery | [axe-wallet-guide](https://github.com/axe-network/axe-wallet-guide) | [Desktop features](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md) |
| Masternodes | [axe-masternode-guide](https://github.com/axe-network/axe-masternode-guide) | [Masternode requirements](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md) |
| Built-in swaps | [axe-swap-guide](https://github.com/axe-network/axe-swap-guide) | [Built-in swap guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md) |
| Security and privacy | [axe-security-guide](https://github.com/axe-network/axe-security-guide) | [Verify official download](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md) |
| Linux wallet management | [axerunner](https://github.com/axe-network/axerunner) | [Axerunner README](https://github.com/axe-network/axerunner) |
| P2Pool mining | [p2pool-axe](https://github.com/axe-network/p2pool-axe) | [p2pool-axe README](https://github.com/axe-network/p2pool-axe) |
| Account overview | [axe-network](https://github.com/axe-network) | [Profile README](https://github.com/axe-network) |

## Popular questions

### Where do I download Axe Wallet safely?

Open the [official release page](https://github.com/axe-network/axe-core-wallet/releases/latest) from this account and choose the file for Windows, macOS or Linux. Compare the file name and SHA-256 value on the release page before you install, and ignore pages that ask for a seed phrase or a payment; the [official download guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-official-download.md) shows the full check.

### How do I protect the seed phrase?

Write the 12 words on paper, keep the paper offline and never type the phrase into a website, chat or support form. If the words were exposed, create a new wallet on a clean device and move remaining AXE there; the [seed phrase safety rules](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-seed-safety.md) list the exact steps.

### Can I swap AXE for BTC or USDT inside the wallet?

Yes. The built-in atomic swap uses an HTLC contract and stays non-custodial at every step. The service fee is 0 percent, while network fees still apply; read the [built-in swap guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md) and the [swap fees guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md) before your first trade.

### Does Axe Wallet require an identity check?

The desktop wallet does not ask for an account, email address or identity document to create and use a wallet. Standard AXE transactions are still public on the chain, and PrivateSend is an opt-in mixing feature; read the [no-KYC wallet guide](https://github.com/axe-network/axe-security-guide/blob/HEAD/axe-wallet-no-kyc.md) for the details.

### Can I run an Axe masternode from this wallet?

The wallet holds the 1,000 AXE collateral and shows the Masternodes tab, while the node runs `axed` on a separate Linux server. Start with the [Axe masternode requirements](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md) and the [setup guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md).

## Repositories

The account keeps the app, the guide hubs and the two Linux tools in separate repositories, so each README describes one job and links back to the main release page for downloads. Use the repository links below to read each README before you open a tool. The app and the guide hubs are released under the MIT licence, and p2pool-axe keeps its GPL-3.0 licence.

[axe-core-wallet](https://github.com/axe-network/axe-core-wallet) is the official Axe Wallet desktop app and the main download page for Windows, macOS and Linux.

[axe-network](https://github.com/axe-network) is this profile repository, with the account overview and links to every guide.

[axe-wallet-guide](https://github.com/axe-network/axe-wallet-guide) holds 12 setup, backup, update and recovery guides for the desktop wallet.

[axe-masternode-guide](https://github.com/axe-network/axe-masternode-guide) holds 10 guides for requirements, collateral, protx registration, status, hosting and PoSe fixes.

[axe-swap-guide](https://github.com/axe-network/axe-swap-guide) holds 8 guides for the built-in BTC and USDT swaps, fees, slippage, timelocks and safety checks.

[axe-security-guide](https://github.com/axe-network/axe-security-guide) holds 11 guides for download checks, phishing, seed safety, PrivateSend and comparisons.

[axerunner](https://github.com/axe-network/axerunner) is a GNU/Linux command-line tool that installs, updates, restarts and checks AXE wallets and daemons.

[p2pool-axe](https://github.com/axe-network/p2pool-axe) is a decentralized P2Pool mining pool implementation for AXE that runs with a local axed node.
