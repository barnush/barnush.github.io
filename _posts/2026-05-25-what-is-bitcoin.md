---
layout: post
title: "What is Bitcoin"
---

Please be aware, that I suffered some data loss so pictures are not available.

## Decentralization
Decentralization is kind of a 'movement' removing the middleman from services, communication, etc. The middleman is useless 90% of the time anyway. Simple question answered: **"Why trust a single entity when you can trust a verifiable system that no one owns?"** Many protocols are built on this fundamental idea, e.g. blockchains, BitTorrent, IPFS, Matrix Protocol...

## So what is a Bitcoin
“Bitcoin is an innovative payment network and a new kind of money.” - [bitcoin.org](https://bitcoin.org) It is an open-source peer-to-peer protocol. Everyone can contribute to its code and review it on GitHub. It is basically a solution for decentralization in finance, removing banks, payment processors, or whatever.

## Decentralization in Bitcoin
Thousands of servers run the **same software**, these are called 'nodes'. When you send bitcoin, the network verifies it using cryptographic rules. Every node tracks the same transactions. This is different from mining. With nodes, we are relaying transactions and basically running the whole network. So if you decide to run a node, you basically improve decentralization and contribute to the network overall. Every transaction ever made is recorded and replicated across all nodes. Every transaction is also transparent. The nodes (not pruned ones) keep a record of the whole blockchain from the very first transaction. The blockchain is currently around **740GB** as of May 2026. This grows around 75GB each year. A pruned node is a lightweight version, meaning you don't have to keep a record of the whole blockchain on your disk, but it also limits your contribution to the network. With a full node, you also provide other nodes the full blockchain history for them to download and get involved in the network. It doesn't even require powerful hardware, just a large amount of bandwidth, but you can control that.

You get the point. Imagine this at a huge scale. (Sorry for my drawing).

## Mining
Without miners there is no blockchain. It is how bitcoin gets created (it has a limit of 21 million BTC) and how transactions get confirmed, without any middleman. For example, when you send bitcoin to one of your loved ones, it gets dropped into a pool called the mempool (mempools live on node servers). Miners pick transactions from this pool, bundle them into a block, and then race to solve a mathematical puzzle. The puzzle is basically finding a number that, when combined with the block data and run through a hash function, produces a result below a certain target. There is no shortcut to solving it, which is why it is expensive in terms of electricity and hardware. Nowadays miners use **ASICs** (Application-Specific Integrated Circuit), so gamers can sleep well. These ASICs just try billions of random numbers until one works.

This is the **Proof of Work** mechanism. The first miner to find the solution broadcasts the block to the network. Other nodes verify it instantly, since checking a solution is trivial even though finding it is not. The winning miner gets a reward in newly created bitcoin, plus the transaction fees from the block. This is the only way new bitcoin ever enters circulation. This topic would worth a whole article on it, so if you really want to understand it, there are really good articles out there: [Investopedia](https://www.investopedia.com/tech/how-does-bitcoin-mining-work/?__cf_chl_f_tk=_6UURrwPVXa_F5d8Ss_MT5GreeXfPqTwFwjGN2G7ojQ-1779876415-1.0.1.1-FKzSVvMF0soYhalvUO8kZ6unpnwS8tH7J3_Cph3K4aQ), [geeksforgeeks](https://www.geeksforgeeks.org/computer-networks/how-does-bitcoin-mining-work/)

## Private and public key
**Private key** is a randomly generated 256-bit number, which means there are roughly 10 to the power of 77 possible values. That number is astronomically large on purpose. Nobody can guess it. If you lose it, your coins are gone permanently, which is also why hardware wallets and seed phrases exist.

**Public key** is derived from the private key using a branch of math called elliptic curve cryptography. The operation is one-way: you can go from private to public, but not back. The public key proves ownership without revealing the secret.

## Wallet address
It is produced by hashing the public key first with **SHA-256**, then with RIPEMD-160, adding a version byte and a checksum, and finally encoding everything in Base58 to avoid confusing characters like zero and the letter O. The result is a 26 to 35 character string that starts with a 1, 3, or bc1 depending on the address type.

...And there is so much more of this. Make sure you check out other articles to get a clear picture. Also check out other blockchains as well like ethereum, solana etc. They can be interesting although I am all-in on **bitcoin**.

This article is for educational purposes only and does not constitute financial or investment advice. Nothing here should be taken as a recommendation to buy, sell, or hold any asset. I am not a financial advisor. Do your own research before making any financial decisions.

## Sources
- <https://bitcoin.org>
- <https://www.blockchain.com/>
