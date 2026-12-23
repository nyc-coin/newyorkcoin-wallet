![NewYorkCoin wallet download](assets/newyorkcoin-desktop-wallet-download-app-banner.png)

# NewYorkCoin Wallet: Desktop Full-Node Wallet for NYC

Hold, send and receive NewYorkCoin (NYC) on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) | `e0acd97ae2baeb5f9eca95f6b85b17709fc169c339503dd9e1ff52103ef4e6aa` |
| [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) | `656f8525b925f762f585f25af4011f231e4fd3c3a10601850d0d7adb9ce973b9` |
| [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) | `5dd3691e4c29e8d5fb4d51aeeb7dacd4cb9831f75a405bc336f67d70a19280e1` |
<!-- SHA256-END -->


> The official NewYorkCoin Core Wallet release ships the desktop wallet and the node tools in one download for three systems.

## What the NewYorkCoin wallet solves

NewYorkCoin is a peer-to-peer digital currency that launched in March 2014. The chain uses scrypt proof of work with 30-second block targets, Kimoto Gravity Well difficulty retargeting and AuxPoW merged mining with chain ID 1985. NewYorkCoin Core Wallet v2.1.2 is the desktop full-node wallet for that network, forked from Litecoin Core v0.21.4 and published under the MIT License.

The wallet keeps your keys on your own computer. It stores and validates the whole chain, shows your balance after the sync finishes, and lets you send and receive NYC without an exchange account. One download serves Windows, macOS and Linux, and the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md">NewYorkCoin core wallet setup guide</a> walks through the first launch, the data folder and the first sync on each system.

Every release page lists a SHA-256 value for each file. Compare your download with the value before you run it; the <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">NewYorkCoin download verification steps</a> give the exact command for Windows, macOS and Linux.

## What the wallet does?

- **Send and receive NYC.** Receive tab addresses start with `R`; bech32 addresses use the `nyc` prefix, and payment requests use the `newyorkcoin:` URI scheme. The Send tab shows the fee field, and the Transactions tab shows the confirmation count. The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md">NewYorkCoin send error fixes</a> cover a stuck or rejected payment.
- **Validate the chain yourself.** The wallet is a full node: it listens on port 17020, speaks protocol 70012 and relays blocks to peers. The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-full-node.md">NewYorkCoin full node guide</a> covers the `nycd` daemon and `nyc-cli` for headless machines.
- **Back up the keys.** `wallet.dat` holds your keys, and File > Backup wallet saves a dated copy while the wallet is closed. The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">wallet.dat backup location guide</a> shows the data folder on each system.
- **Restore and migrate.** Restore a saved file into a fresh install, or move a 2014-era wallet into v2.1.2. The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-restore-wallet-dat.md">wallet.dat restore guide</a> gives the step order.
- **Mine and merge-mine.** The node exposes the `getauxblock` RPC with chain ID 1985 for AuxPoW merged mining. The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> covers hardware, pools and node setup.
- **Check fees and security.** Fee rules and the zero-fee claim are covered in the <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md">NewYorkCoin fee explainer</a>. The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md">wallet safety checks</a> list the requests to refuse.

## Common problems and quick fixes

Install the current release from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin release page</a> first, then follow the guide for the symptom you see:

- **0 connections or a stuck sync.** Check the release version, the peer list and the firewall in the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">sync troubleshooting guide</a>.
- **The window freezes during the first sync.** Keep free disk space and let the progress figure move; the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-freezes.md">wallet freeze guide</a> explains how to restart safely.
- **The window never opens after the splash screen.** Read the log, check for a second running wallet and start with a fresh data folder; see the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-wont-open.md">startup fixes</a>.
- **Zero balance after a reset or restore.** Confirm the sync state and which wallet file the client opened; the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md">zero balance checks</a> cover the steps.
- **Antivirus flags or deletes the installer.** Check the hash and the source in the <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-antivirus.md">antivirus flag guide</a>; do not switch the antivirus off.
- **An old wallet shows the urgent alert warning.** The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-alert-key-compromised.md">alert key compromised explainer</a> covers the legacy warning and the v2.1.2 client.

## Questions people ask

### Which wallet version is current?

The current release is v2.1.2, published on 20 December 2026. The download table above lists the Windows, macOS and Linux files with their SHA-256 values.

### Which systems does the wallet run on?

The wallet runs on Windows 10 (1909) or later 64-bit, macOS 12 or later, and Linux x64 with Ubuntu 20.04 or an equivalent distribution. Each file has its own install steps in the section below.

### Where is my wallet file stored?

The wallet file is `wallet.dat` inside the data folder: `%APPDATA%\NewYorkCoin` on Windows, `~/Library/Application Support/NewYorkCoin` on macOS and `~/.newyorkcoin` on Linux. Settings shows the folder in use.

### Is the NewYorkCoin wallet safe to use?

Install the verified file from this release page, set a wallet password and keep an offline copy of `wallet.dat`. No one from the project will ask for a recovery phrase, a private key or your wallet file.

### How long does the first sync take?

The chain holds more than 13.2 million blocks, so a fresh data folder takes a long time to sync. The status bar shows connections and progress; keep the computer awake until it reaches the network height.

## How to install NewYorkCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe">NewYorkCoin-core-wallet-v2.1.2-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `e0acd97ae2baeb5f9eca95f6b85b17709fc169c339503dd9e1ff52103ef4e6aa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg">NewYorkCoin-core-wallet-v2.1.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `656f8525b925f762f585f25af4011f231e4fd3c3a10601850d0d7adb9ce973b9`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip && unzip -o app.zip && chmod +x newyorkcoin-qt && ./newyorkcoin-qt
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip">NewYorkCoin-core-wallet-v2.1.2-linux.zip</a>.
2. Extract the archive.
3. Run `newyorkcoin-qt`.

Check the download: run the command below and compare the result with `5dd3691e4c29e8d5fb4d51aeeb7dacd4cb9831f75a405bc336f67d70a19280e1`.

```bash
sha256sum app.zip
```


## About and license

NewYorkCoin Core Wallet is the official desktop wallet for the NewYorkCoin (NYC) network, published by the `nyc-coin` account under the MIT License. The license text is in the LICENSE file of this repository. The wallet source is forked from Litecoin Core v0.21.4 and keeps the NewYorkCoin chain parameters, the `R` address prefix and the 30-second block target.

Report wallet issues on this repository. The other repositories in the account publish the node notes and the Ledger app resources, and the guide hubs cover wallet, safety and mining tasks in detail.
