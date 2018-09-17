# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/VXDsTpX

***

## Masternodes

A Masternode refers to the idea of putting up a specific number of coins (500,000 SHDB) as collateral to create a full node. This node will actively participate in the ShardBit network, propagating and verifying transactions and the like. Over time, as a reward for keeping a Masternode active, you'll receive rewards paid to the collateral's address. Running a Masternode does come with some costs, though, as you must keep an active daemon process running 24/7 on an external VPS and have a verified collateral transaction that you can't interact with so long as the Masternode is running.

***

**Contents**
- [Collateral Maturation Time](#collateral-maturation-time)
- [Masternode Statuses](#masternode-statuses)
- [VIN Error on Start](#vin-error-on-start)
- [Is My Masternode Running?](#is-my-masternode-running)
- [Where Are My Rewards?](#where-are-my-rewards)

***

### Collateral Maturation Time

Before setting up a Masternode, you must make sure that your collateral transaction--exactly 500,000 SHDB--has at least 1000 confirmations. Once your Masternode becomes active, however, you will receive your first reward relatively quickly. It should take ~20 hours for your collateral to reach the 1000 confirmations.

***

### Masternode Statuses

0 = Your Masternode has not been processed by the network yet. This could be for a multitude of reasons, but you probably just need to start/restart it from your Desktop wallet.

1 = Your Masternode has been successfully enabled through a "hot-wallet" configuration. It is actively participating in the ShardBit network, and as a result you will soon be receiving rewards. If you want to ensure that it's running, you can check to see if it's listed on the block explorer.

2 = Your Masternode is configured improperly or is unable to be found by the network. This means primarily that something is wrong with your Masternode. Make sure to check over every aspect of the configuration (Privkey, TXID, Output Index), and ensure that your collateral transaction has at least 1000 confirmations.

3 = Your Masternode is currently inactive.

4 = Your Masternode collateral hasn't reached the minimum of 1000 confirmations. Please refer to the number of confirmations in your wallet, this typically takes ~20 hours.

5 = Not currently used \
6 = Your Masternode port is closed. \
7 = Your Masternode port is open.

8 = Your Masternode is currently syncing. You must wait for it to finish syncing before starting from your Desktop wallet.

9 = Your Masternode has been successfully enabled from a "cold-wallet" installed on a remote computer. It is actively participating in the ShardBit network, and as a result you will soon be receiving rewards. If you want to ensure that it's running, you can check to see if it's listed on a block explorer.

***

### VIN Error on Start

If your Masternode is getting a VIN Error on startup, this means that something is specifically wrong with your configuration. There may be a few reasons for this:

- The transaction has not matured. Remember that you'll need to wait at least 1000 confirmations
- You didn't deposit the collateral in EXACTLY one transaction
- You may have spent some of the collateral SHDB in another transaction
- You have a problem with your configuration file. Make sure that everything is correct

Make sure to check over everything. If you still cannot get it working, contact the developers or a Community Helper in the Discord: https://discord.gg/VXDsTpX

***

### Is My Masternode Running?

In order to check if your Masternode is currently running, first check to see if you can find your Masternode enabled on one of ShardBit's explorers. If so, then make sure if your VPS/Desktop wallet is showing the correct status. 

- For those users whom implemented a "cold-wallet" configuration, go to your VPS and type "./shardbitd masternode status". If your VPS shows a status of "9," then your Masternode is currently active. If your VPS shows any other status, refer to the above section regarding Masternode statuses - [Status Guide](#masternode-statuses)

- For those users whom implemented a "hot-wallet" configuration, go to "Help/Debug Window/Console" in your Desktop wallet and type "masternode status". If your VPS shows a status of "1," then your Masternode is currently active. If your VPS shows any other status, refer to the above section regarding Masternode statuses - [Status Guide](#masternode-statuses)

***

### Where Are My Rewards?

Due to ShardBit's implemented queue system, Masternode rewards are actually pretty regular throughout. You'll receive a reward when your Masternode is the Masternode that hasn't received a reward in the longest period of time. This is also why you receive a reward quickly when you first start your Masternode--because the system realizes that you've never received a reward and thus bumps you to the front of the queue.