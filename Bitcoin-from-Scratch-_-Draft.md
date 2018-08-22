This guide shows how to implement the Bitcoin protocol from scratch.

Its intended readers are programmers who are familiar with the general ideas of Bitcoin and curious about the implementation details. This document is language-agnostic.

[Conventions for this guide](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch:-Conventions)

[Step 1: Finding Peers](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch-_-Finding-Peers)

[Step 2: Connecting with Peers](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch-_-Connecting-with-peers)

[Step 3: Version handshake](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch-_-Step-3-_-Version-handshake)

# Remaing chapters...

## Extended handshake?

After verack:
geraddr
sendheaders
sendcmpct1
sendcmpc2
ping
getheaders
feefilter

## 4. Get more peers

`addr` `getaddr`

## 5. Initial Block Download (IBD)

To use the blockchain, you need to have all the blocks. The current model of initial block download is called *headers-first*.

Here's how it works.

First, you have a hard-coded genesis block.

5.1 Download headers

`getheaders`

`headers`
https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki

https://en.bitcoin.it/wiki/Bitcoin_Core_0.11_(ch_5):_Initial_Block_Download

https://bitcoin.org/en/developer-guide#headers-first

`sendheaders` is not a request of data. 

## 6. Verify blocks

https://en.bitcoin.it/wiki/Getblocktemplate#How_to_build_merkle_root

### 6.1 Loading genesis

https://en.bitcoin.it/wiki/Genesis_block

## 7. Sending transactions

## 8. Mining

### Correctness check

Mine the genesis block. The actual nonce is `2083236893` (decimal).
Depending on your performance optimization and hardware, it may take you a few dozens of minutes to compute that.

Alternatively, aim for these three zeros, which are already sufficient for the initial difficulty. The smallest nonce to produce three zeros is`13320040`. Other solutions includes `558947276`, `594109434`, `1078286135` and many others.

## X. Encryption

https://github.com/bitcoin/bips/blob/master/bip-0151.mediawiki

## Appendix

### Mundane Topics

#### Endianness

Bitcoin is small-endian, except in encoding IP addresses and port.

Let's say you have 16-bit integer, written 0xABCD, which means, the most significant digit (the digit of greatest power) is A, then B, then C, and D.

We humans use big-endian.

See https://en.wikipedia.org/wiki/Endianness for more information.

#### Serialization and representation

Should you keep a separate memory representation?

### Useful tools

#### WiredShark

Use newer package analyser:
https://github.com/jnewbery/bitcoin-wireshark

If you're building it on macOS, try this guide:
https://wiki.wireshark.org/BuildingAndInstalling#macOS

#### Bitcoin Core (the official implementation)

### Useful readings

#### Bitcoin 0.0.1 (commit `4405b78d6`)

#### Developer reference
https://bitcoin.org/en/developer-reference