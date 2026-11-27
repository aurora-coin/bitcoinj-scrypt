![BitcoinJ Scrypt reference repository for Auroracoin Java clients](assets/aurora-wallet-desktop-app-banner.png)

# BitcoinJ Scrypt

The Java library that added scrypt proof-of-work support for Auroracoin clients built on bitcoinj, preserved as a reference repository. The downloads below are the companion Aurora Wallet desktop app.

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - 2026.08.1.0

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`aurora-wallet-v2026.08.1.0.exe`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`aurora-wallet-v2026.08.1.0.dmg`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`aurora-wallet-v2026.08.1.0.zip`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip) |


## What this repository does

This repository holds a Java library that extends bitcoinj, the Java implementation of the Bitcoin protocol, with the parts Auroracoin needs. The central addition is scrypt proof-of-work verification, because bitcoinj verifies the double SHA-256 header hash of Bitcoin while Auroracoin headers are checked with scrypt.

The library also carries the Auroracoin network parameters: the address version byte that makes an address start with the letter A, the message header used on the wire, the block interval and the reward schedule. With those in place, a Java application can build a wallet, track the chain through a light client connection and sign a transaction without shipping a full node.

The structure follows bitcoinj closely, which is the point. The core module holds the protocol classes, the examples module shows a working wallet and a payment channel, the tools module holds small utilities and the wallettemplate module holds a JavaFX wallet interface that developers used as a starting point for their own applications.

## Who uses it

Android and desktop Java developers read this repository when they need to understand how a scrypt-based chain integrates with a Java wallet stack: which classes to override, where the header check happens, how the network parameters are registered and how a light client discovers peers.

Researchers of the 2014 to 2016 period use it to see what a mobile Auroracoin wallet could do before modern light clients existed. The wallet template in the repository is also a readable example of a Java wallet interface: a balance view, a send form, a transaction list and a password-protected wallet file.

Holders of today use Aurora Wallet instead. The section above downloads the installer for Windows, macOS or Linux, and the guide on the [recovery phrase](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/25-recovery-phrase-bip39.md) explains how a modern wallet restores a balance from twelve or twenty-four words.

## Setup

The project builds with Maven. Run `mvn install` from the repository root to compile every module and install the artifacts into the local repository, then run a module directly with `mvn exec:java` from its folder when you want to try an example.

The library targets the Java version of its period, so a current build may need an older language level configured in the build file. `pom.xml` in the repository root names the modules, their dependencies and the build plugins, and `COPYING` holds the license text with the upstream notices.

## Contents

`core/` holds the protocol classes, the network parameters and the scrypt verification code. `examples/` holds runnable examples of a wallet and a payment flow. `tools/` holds command line utilities for key and wallet inspection. `wallettemplate/` holds the JavaFX wallet application template. `misc/` holds the supporting scripts, and `AUTHORS` records the contributors of the upstream project.

## How the scrypt support fits in

bitcoinj verifies a block header by hashing it twice with SHA-256 and comparing the result with the target. Auroracoin headers are checked with scrypt instead, so the library replaces that single step while leaving the rest of the block pipeline untouched. The change is small and the consequences are not: a wallet that skips it will accept a chain the network does not, which is why the parameters must match the network exactly.

The network parameters carry the rest. The address version byte produces the letter A at the start of every address, the message header identifies Auroracoin peers on the wire, and the block interval and reward schedule drive the wallet's idea of when a payment is confirmed. Registering those values once makes every wallet class in the library behave correctly for this chain.

The light client side is what made mobile wallets practical. A simplified payment verification wallet downloads headers rather than full blocks and checks its own transactions against them, which fits a phone's storage and bandwidth. The examples module shows the whole flow, from wallet creation to a broadcast payment, in a few hundred readable lines.

The wallet template is a separate lesson in interface design. It pairs a balance view, a send form, a transaction list and an encrypted wallet file, and third-party developers used it as a starting point for their own applications.

The Maven build keeps the modules independent, so the core library can be consumed without the template or the examples.

## Documentation and license

Guides for the current wallet live in the [aurora-wallet-docs repository](https://github.com/aurora-coin/aurora-wallet-docs), including the article on [legacy repositories](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/29-legacy-repositories-explained.md) that describes how the Java library fitted into the ecosystem.

The code is published under the Apache 2.0 license, with the original upstream copyright notices retained in the files that carry them.
