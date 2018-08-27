This guide shows how to implement the Bitcoin protocol from scratch.

Its intended readers are programmers who are familiar with the general ideas of Bitcoin and curious about the implementation details. This document is language-agnostic.

## Table of contents

[Conventions for this guide](#conventions)

[Step 1: Finding Peers](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch-_-Finding-Peers)

[Step 2: Connecting with Peers](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch-_-Connecting-with-peers)

[Step 3: Version handshake](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch-_-Step-3-_-Version-handshake)

[Step 4: Initial block download](https://github.com/blaesus/diy-bitcoin/wiki/Bitcoin-from-Scratch-_-IBD)

# Remaing chapters...

## 1. Finding Peers

As Bitcoin is a peer-to-peer protocol, it is easier to start implementation with finding peers, which can be used as standards for future development. Bitcoin is based on **TCP/IP**: we need peers' **IP addresses** and **ports**.

### 1.1 Get list of bootstrapping domains

Generally, peer addresses come from other peers. But obviously we need to first connect to some peers to achieve that. This process is called node discovery or bootstrapping.

The current bootstrapping strategy is for clients to resolve a list of domain names. One such list can be found in Bitcoin core's [chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/chainparams.cpp). (Search for `vSeeds.emplace_back`.)

As of 20 August 2018, the bootstrapping domains are:

```
"seed.bitcoin.sipa.be",
"dnsseed.bluematt.me",
"dnsseed.bitcoin.dashjr.org",
"seed.bitcoinstats.com",
"seed.bitcoin.jonasschnelli.ch",
"seed.btc.petertodd.org",
"seed.bitcoin.sprovoost.nl"
```

### 1.2 Domain resolution

Resolve the bootstrapping domains and the `A` records refers to IP addresses of the Bitcoin peers.

DNS resolution cannot tell us the port of a peer. Basically everyone uses `8333` for mainnet and `18333` for testnet. You most likely want to use `8333`.

### 1.3 Save the list

You can save the resolved list on disk and load upon program startup, otherwise you'll need to perform the DNS very time the program is launched.

### Correctness check

Connect to the resolved IPs manually on `8333` (say, `telnet HOST 8333`). If it connects then you're probably doing it right. Nodes are not constantly online, though. Try a few to make sure. If you're doing this with a library that takes addresses and ports in binary formats, pay attention to endianness. Also, make sure that your firewall/local ISP allow traffic to 8333 (see if the official implementation works).

### Possible shortcuts
- Resolve names manually, so that you don't have to perform the one-off DNS.
- Hard-code peer list (in IP address) so that you can avoid touching file IO.
- Skip IPv6 peers. (The majority of nodes are on still IPv4.)

### Reference

https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#DNS_Addresses

## 2. Connecting with peers

After obtaining a list of peers’ addresses, we need to connect to peers via TCP, we being the client and they being the servers.

Bitcoin Core by default only takes 125 peers, 8 of which are outgoing. To conserve socket slots of perts, close the sockets nicely when your program exits. If you implement concurrent connections, don't connect to too many peers at the same time.

### Correctness check

Depending on the exact manner of you impelmentation of networking, your program probably receive a signal about whether the connection is successful.

Alternatively, use a packet sniffer to check that [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#CONNECTION-ESTABLISHMENT) is performed on the remote 8333 port.

No further communication is epxected after TCP handshake, as Bitcoin servers waits for clients to greet with `version` first (see the version handshake section).

### Possible shortcuts

- Ignore incoming connections (as no one would connect to us yet),
- Connect to only one server at one time, so that you don't need concurrency mechanisms.
- Skip subnet segregation (you’re not supposed to connect to multiple IPs of the same /16 subnet to prevent connecting to only malicious nodds)

## Extended handshake?

After verack, Bitcoin Core emits the following commands:
```
geraddr
sendheaders
sendcmpct1
sendcmpct2
ping
getheaders
feefilter
```

## 4. Get more peers

`addr` `getaddr`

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

Wireshark is a packet sniffer, which has a built-in "dissector" for Bitcoin packets that tells you exactly what each byte means.

The release on the [official website](https://www.wireshark.org/) is quite old as of writing, and the dissector cannot handle new packets such as `sendcompt`. I put together a [newer dissector](https://github.com/blaesus/bitcoin-wireshark) based on (https://github.com/jnewbery/bitcoin-wireshark) that does handle the new packets.

If you're building WireShark on macOS, try this guide:
https://wiki.wireshark.org/BuildingAndInstalling#macOS

#### Bitcoin Core (the official implementation)

Combined with Wireshark, [Bitcoin Core](https://bitcoin.org/en/download) acts as a reliable source of update and well-formed Bitcoin packets.

### Useful references

#### Bitcoin 0.0.1

Bitcoin 0.0.1 is the first version of Bitcoin released by Satoshi. This is not the first commit of https://github.com/bitcoin/bitcoin, which is already 0.1.5.

I have a mirror of Bitcoin 0.0.1: https://github.com/blaesus/bitcoin-0.0.1

#### Bitcoin Wiki

https://en.bitcoin.it/wiki/Main_Page

It is usually quite thorough and accurate, especially regarding foundational features. On newer features and alternations of the protocol, however, it is sometimes convoluted.

#### Bitcoin StackExchange

https://bitcoin.stackexchange.com/

A useful companion to the Bitcoin Wiki. When there is a QA on a specific topic, Bitcoin.SE is often clearer and deeper than Bitcoin Wiki.

#### Bitcoin Core (the current code)

Let me be honest, I can't quite trace the codebase, and rarely did I ever figure something out from reading the codebase. But this is the ultimate reference.

## Conventions

### Integers

This document uses C-style type labels. `uint32` means "unsigned integer of 32 bits" (0 ~ 4294967295), `int8` means "(signed) integer of 8 bits" (-128 ~ 127). Bytes are assumed to be 8 bits.

### Number representation

Unless otherwise specified, literal numbers (like `70015`) are decimal and big-endian (like "normal" numbers). For example, `70015` is seventy-thousand and fifteen.

Numbers prefixed with `0x` are hexadecimal, which are small-endian on byte level and big-endian on bit level. For example, the Bitcoin mainnet magic number would be written as `0xF9BEB4D9`, with `0xF9` as the *least* significant byte. Within `0xF9`, `0xF` is the more significant digit: when converted to decimal, `0xF9` = 15 * 16 + 9 = 249.

Data read from dumps follows the Bitcoin endianness (small except for IP address and port).

### Pronouns
Singular personal pronouns are human; plural are nodes: `I` means the author; `you` means the reader; `we` refers to the software you and I are working on; `they` are other nodes run by other people.

### Terminology

`Node`s and `peer`s are synonyms. There are other programming speaking the Bitcoin protocol. Byte streams are a series of bytes.