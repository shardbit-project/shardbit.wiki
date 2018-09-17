# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/VXDsTpX

***

## Daemon

Each individual piece of software connected to the ShardBit network operates through an application known as the "daemon. Each instance of this application communicates with one another, forming the basis of the peer-to-peer system. They exchange data throughout the network in the form of individual transactions and are responsible for managing and interacting with the blockchain.

***

## GUI Wallet

The GUI Wallet is perhaps the most important piece of software connected to ShardBit's blockchain. It is the main user-facing application that manages the private keys to your individual assets, and can be conceptualized as the "control panel" through which you interact with the blockchain in its entirety. Compiled versions of ShardBit's wallets for Windows, Mac, and Linux are currently available for download [here](https://github.com/shardbit-project/shardbit/wiki).

***

**Contents**
- [No Connections](#no-connections)
- [Where is my Data Folder?](#where-is-my-data-folder)
- [Balance Discrepancies](#balance-discrepancies)
- [Enabling Coin Control](#enabling-coin-control)
- [Updating Daemon](#updating-daemon)
- [Updating Wallet](#updating-wallet)

***

### No Connections

If you find your daemon or wallet with no connections, you'll need to manually add connections through the shardbit.conf file. Ask in the Discord for a list of nodes: https://discord.gg/VXDsTpX

***

### Where is my Data Folder?

- Mac: ~/Library/Application Support/ShardBit
- Windows: %APPDATA/ShardBit
- Linux: ~/.shardbit

***

### Balance Discrepancies

If you find your GUI wallet with a discrepancy regarding the balance, the first thing you should do in your wallet is go to "Help", then click on "Debug Window," and the Console tab. Type the word "repairwallet" (no quotes), and see if the problem resolves itself. Otherwise, you'll probably need to resync your copy of the chain, which you can do through applying the latest version of the bootstrap, as mentioned [here](#no-connections)

***

### Enabling Coin Control

In order to enable and display Coin Control, go to "Settings", then "Options", and click on the "Display" tab. Click on the checkbox next to "Display coin control features (experts only!)" and close the "Options" menu. Then go to "Send" and click on the newly created "Inputs" button.

***

### Updating Daemon

In order to update the daemon when a new version comes out, simply follow the following steps:

- Install libraries (sudo apt-get install wget unzip)
- Kill the shardbitd process (sudo killall shardbitd)
- Remove the old daemon (sudo rm shardbitd)
- Download the new daemon (sudo wget [daemon download link])
- Unzip daemon from zip file (sudo unzip [daemon zip file])
- Start new daemon process (sudo ./shardbitd --daemon)
- Check to see if it's running (sudo ./shardbitd getinfo)

One-liner: 

- sudo apt-get install wget unzip; sudo killall shardbitd; sleep 3; sudo rm shardbitd; sudo wget https://github.com/shardbit-project/shardbit/releases/download/v1.0.0.0/shardbit-daemon-v1.0.0.0.zip; sudo unzip shardbit-daemon-v1.0.0.0.zip; sudo rm shardbit-daemon-v1.0.0.0.zip; sudo ./shardbitd --daemon; sudo ./shardbitd getinfo

***

### Updating Wallet

Updating the GUI wallet is as simple as just closing the old wallet, removing it, and replacing it with the new wallet. The data folder is the same across all versions.