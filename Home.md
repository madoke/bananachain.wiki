# Introduction

## Origins
Made popular by Satoshi Nakamoto in 2008, the blockchain technology stands on the shoulders of previous researches like [Peer to Peer](https://pt.wikipedia.org/wiki/Peer-to-peer), [Public Key Cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography), [Timestamping](https://en.wikipedia.org/wiki/Trusted_timestamping) and Adam Back's [Hashcash](http://www.hashcash.org/papers/hashcash.pdf). With a remarkable orchestration of such technologies, Satoshi proposes an approach to solving the [double spending](https://en.wikipedia.org/wiki/Double-spending) problem on a peer to peer network, making it possible for all peers to agree on a distributed ledger, which is so far the strongest known approach for a decentralised currency and economy, [Bitcoin](https://bitcoin.org/bitcoin.pdf).

## Blockchain, the new meta
Since its original appearance with bitcoin, projects started bloom on the blockchain space, and attention slowly shifting from cryptocurrencies to alternative applications like [Ethereum](https://github.com/ethereum/wiki/wiki/White-Paper). However, most of the information available on blockchain technology is still tightly coupled with the idea of digital money, mostly due to bitcoin being the first and most popular implementation. In this article I will try to derive a more generic interpretation of what is blockchain technology.

# Basics

## What is a blockchain ?
While there are different interpretations and implementations, we can look to blockchains as data stores which run on several peers without a centralised coordination while agreeing to the same set of data. The game changing difference from traditional data stores is that blockchains remove the element of trust between two parties exchanging information in the data store because none of them is able to corrupt the data without significant effort (CPU, electricity, money), and both of them are able to validate and help maintain the data secure.

> A blockchain is a distributed database, where existing data is **probably** immutable, and new data is added via **consensus** mechanism.
>  <br /> - *madoke*


## Definition of block
We can think of blocks as the underlying data structures that actually hold the information on our database. The They're made up of several fields and can store pretty much any kind of digital data. When looking at an individual block, we need to consider two important fields: **data** and **hash**. While the first stores the actual block's data, the latter is calculated, based on the other fields. A block’s integrity is determined by checking the block’s hash against the specific blockchain rules.

![Block](https://github.com/madoke/bananachain/raw/master/bananachain-wiki/img/block.png)

## Linking blocks together
Every new block that is added to the chain (with the exception of the first) contains a field with the hash of the previous block. This field is included in the block’s hash, which not only gets the blocks to form a chain, but also implies, that if an individual block is changed, all the blocks starting from it would have to be rehashed. A chain is valid if all the blocks are also valid.
Blocks are linked together by including the hash of the previous block on the current block

![Blockchain](https://github.com/madoke/bananachain/raw/master/bananachain-wiki/img/blockchain.png)

## Adding new blocks
There are different methods for generating new blocks. I’ll focus on “Proof of Work”, which is used on the bitcoin blockchain. Using PoW, a block is considered valid, if its hash begins with a number of zero bits. In order to implement the PoW, a field called nonce, which is also part of the hash, is incremented until a hash is found that satisfies the PoW. A really dumb and simple mining algorithm could be like this:
```java
while(true) {
  hash == sha256(data, previous_hash, nonce++)
  if(starts_with_n_zeros(hash, n_zeros) {
    // block found !
    break;
  }
}
```

## Consensus
Whenever a new block is found, the node broadcasts it to the network. Other nodes validate the block and accept it if its valid. The longest chain, which has the biggest proof of work, is always considered the valid one, so when nodes receive and accept the new block, they discard the previous chain. In the case that two nodes broadcast more than one different valid blocks at the same time, nodes will store all the possible chains and start working on the first one they’ve received. The alternative chains will be discarded or replace the current one, when the next block is found.

## What now ?
Blockchain technology is still gaining traction, and as it does so, lots of people are writing about it. There’s a variety of information online, some of it might be incorrect, so always check your sources, and most definitely don’t stick just to this article. Here’s a couple of resources:
- [Bitcoin Whitepaper: Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf)
- [Ethereum Whitepaper: A Next-Generation Smart Contract and Decentralized Application Platform](https://github.com/ethereum/wiki/wiki/White-Paper)
- [Nakamoto Institute](http://nakamotoinstitute.org/)