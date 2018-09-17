# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/VXDsTpX

***

## Staking 

Staking refers to the process of holding coins in your open wallet, connected to the network. Over time, your coins will "stake" in a process similar to mining, in which they'll earn SHDB based on the number of coins that are staking. The more coins that are staking, the more likely that you'll get a stake over time, however the chance of you earning a reward is still random throughout. As a result, the estimated time mentioned in the wallet simply refers to the average time that you'll receive a reward by. 

***

**Contents**
- [Staking Maturation Time](#staking-maturation-time)
- [Optimizing Staking Inputs](#optimizing-staking-inputs)
- [Where Are My Rewards?](#where-are-my-rewards)
- [What is an Orphan?](#what-is-an-orphan)

***

### Staking Maturation Time

In order to ensure the security of the network, all coins in your ShardBit wallet will take 24 hours to mature. If you move your coins or send a transaction that includes coins that are currently staking, those coins will have to re-mature. You can use the "Coin Control" Feature that can be enabled in your wallet's settings to pick and choose the coins sent in a transaction, ensuring that you don't accidentally interfere with your staking coins.

***

### Optimizing Staking Inputs

There are a few different ways to optimize your staking. Perhaps the most convenient and beneficial way is to simply split your coins into multiple different addresses. Your wallet will do this by default over time. The point of doing this is to artificially create more inputs, all of which can find a stake at any given time. For example:

- You have a single input containing 1000 SHDB in your wallet. This input can receive a single stake. When it does, the input will need to re-mature, so you will have to wait another 24 hours before the input will be able to stake again. This means that you have the ability to receive only a single stake daily.
- You have two inputs each containing 500 SHDB. These two inputs each will have less coin weight than they would combined; however when one input receives a stake and needs to re-mature, the other input will still be actively trying to receive a PoS block. This means that you have the opportunity to receive two stakes daily

Using the above example, in spite of the fact that the individual with two inputs can receive two stakes daily, the individual with one input has a greater chance of finding a stake, due to a higher coin weight. If the network weight is high enough, the individual with a single input will get more stakes, simple because neither may get more than a block daily. In order to truly optimize your staking returns, experiment with multiple input sizes and see which works best with the current network weight.

***

### Where Are My Rewards?

Staking is inherently random. The only true way to improve your chances of receiving a stake is to increase the number of coins staking in your wallet. As a result, it's impossible to predict when you'll receive a reward. Simply keep your wallet open and unlocked and you'll get rewarded eventually. Make sure that your wallet is unlocked and you're connected to the network as well. If you continue to have problems, contact one of the developers in the Discord: https://discord.gg/VXDsTpX

***

### What is an Orphan?

"Orphan blocks are those blocks which are not accepted into the blockchain network due to a time lag in the acceptance of the block in question into the blockchain as compared to the other qualifying block. Orphan blocks are valid and verified blocks, but are rejected ones. They are also called detached blocks as they exist in isolation from the blockchain."

In regards to ShardBit, an orphan block in relation to a stake simply refers to an instance where someone else found a stake at the same time, but theirs was accepted just a little bit faster. As a result, in spite of the fact that they're both valid, the other stake is the one added to the chain. Don't worry if you get an orphan, nothing's inherently wrong. Just keep staking and you'll find another valid stake soon.