This guide shows how to implement the Bitcoin protocol from scratch.

Its intended readers are programmers who are familiar with the [general ideas of Bitcoin](https://bitcoin.org/bitcoin.pdf) and curious about the implementation details. This document is language-agnostic.

This is a **work in progress** and later sections contains unfinished drafts. I'll update the guide while I figure out the remaining parts of Bitcoin.

## Table of contents

[Step 1: Finding Peers](#1-finding-peers)

[Step 2: Connecting with Peers](#2-connecting-with-peers)

[Step 3: Version handshake](#3-version-handshake)

[Step 4: Manage peers](#4-managing-peers)

[Step 5: Initial block download](#5-initial-block-download-ibd)

[Appendix](#appendix)
- [Conventions for this guide](#conventions)
- [Byte-order](#byte-order)
- [Useful tools](#useful-tools)
- [Useful references](#useful-references)

## 1. Finding Peers

As Bitcoin is a peer-to-peer protocol, it is easier to start implementation with finding peers, which can be used as standards for future development. Bitcoin is based on **TCP/IP**: we need peers' **IP addresses** and **ports**.

### 1.0 The concept of "network"

There are multiple "networks" (i.e. sets of peers) that runs the Bitcoin protocol. The primary network is called `mainnet`. There is also a `testnet` and a `testnetv3`. Bitcoin programs on `testnetv3` could be the same as the one that runs on `mainnet`, but the peers on two networks would be working on two blockchains. Networks are separated by a few parameters, documented in [chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/chainparams.cpp), including: 
1. "magic number" that prepends every peer-to-peers messages,
2. genesis block, which as a initial hash determines the validity of all other blocks,
3. default port number, and
4. different sets of DNS names (see below).

The parameters included in this guide is for `mainnet` unless otherwise specified.

### 1.1 Get list of bootstrapping domains

Bitcoin is decentralised and generally you obtain peer lists from peers. However we need to have an initial list of peers to begin with. We need to bootstrap our knowledge of protocol peers.

As of 20 August 2018, the bootstrapping domains for mainnet used by Bitcoin Core are:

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

Resolve the bootstrapping domains and the returned *A* records are **IP addresses** of peers.

As for **port**, you can assume that the bootstrapped nodes listen on `8333`.

### 1.3 Save the list

You can save the resolved list on disk and load upon program startup, otherwise you'll need to perform the DNS very time the program is launched.

### Correctness check

Connect to the resolved IPs manually on `8333` (say, `telnet 1.2.3.4 8333`). If it connects then you're probably doing it right. Nodes are not constantly online, though. Try a few to make sure.

If your networking library takes addresses and ports in binary formats, pay attention to [byte-order](#byte-order). Also, make sure that your firewall/local ISP allow traffic to `8333` (can be confirmed by observing the official implementation).

### Possible shortcuts
- Resolve names manually, so that you don't have to code DNS.
- Hard-code peer list in program so that you can avoid touching file IO for save/load.
- Skip IPv6 peers. (~80% of addresses are IPv4.)

### Reference

https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#DNS_Addresses

## 2. Connecting with peers

After obtaining a list of peers, we need to connect to peers via TCP, we being the client and they being the servers.

Note that Bitcoin Core (our most likely peer) by default only takes 125 peers, 8 of which are outgoing. To conserve socket slots of peers, close the sockets nicely when your program exits. If you implement concurrent connections, don't connect to too many peers at the same time.

### Correctness check

Your networking library would probably notify your program when the TCP connection is established.

Alternatively, use a packet sniffer to check that [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#CONNECTION-ESTABLISHMENT) is performed on the remote 8333 port.

No further communication is expected after TCP handshake, as Bitcoin servers waits for clients to greet with `version` first (see the version handshake section).

### Possible shortcuts

- Ignore incoming connections (as no one would connect to us yet)
- Connect to only one server at one time, so that you don't need concurrency
- Skip subnet segregation (you’re not supposed to connect to multiple IPs of the same /16 subnet, to prevent connecting to only malicious nodes)

## 3. Version handshake

To carry out any communication, two peers first need to shake hands to confirm acceptance of each others' protocol. The handshake is performed by client and server sending `version` and `verack` messages to each other in this manner:

```
client->server: version
server->client: verack, version
client->server: verack
```

### 3.1 Handling `message`s

Bitcoin nodes converse with each other in a format called `message`.

A `message` starts with a `header`, which is usually followed by a `payload`.

Message header is 24-byte wide:
```
bytes | content
-------------------------------------------------------------------
  4   | magic number (0xf9beb4d9 for mainnet)
 12   | command (ascii)
  4   | payload length (in bytes)
  4   | payload checksum (First 4 bytes of sha256(sha256(payload))
```

`payload` structure varies from command to command. The following sections are about `payload` generation.

#### Parsing and serializing `message`s

Between peers, messages are *byte streams*. Upon receiving the bytes, you likely want to convert the bytes into a *memory entity* (such as *struct* or *object*) so that they can be handled natively.

So basically you'll need to write a set of three functions for each type of message payload:
a **constructor**, that creates an entity that represents the payload in memory;
a **serializer**, that turns the entity into byte streams to be sent to wires (or stored in files);
a **parser**, that reads from byte stream and piece together the memory entity.

*Message headers are structured identically for all payloads*. You only need one set of constructor-serializer-parser for message headers.

#### Handling incoming packets

Here's one way to handle incoming bytes.

When the peer sends some bytes, we first check whether it starts with the magic. If so, it is a message header, if not, then it is either a part of payload (if we are expecting payload) or something goes wrong in transmission.

If it is a header, we call the message header parser. It will indicate the length of payload. If length is greater than zero, we save the message header and wait to receive the payload. Depending on the payload size, the peer may take multiple packets to finish sending it to us. The header would also tell us type of the payload, so that we can call the correct parser.

When we receive a number of bytes as specified by the header, we calculate the checksum. If checksum matches, we call the payload parser of the type and use the incoming information.

If something goes wrong, we just start over and wait for a magic number.

### Reference for `message`
https://en.bitcoin.it/wiki/Protocol_documentation#Message_structure

### 3.2 Making `verack` message

`verack` is only a message header and has no payload: a simple message suitable for the first message to implement.

Here is a dump of a `verack` message, which is identical for any node on the mainnet.

```
0000   f9 be b4 d9 76 65 72 61 63 6b 00 00 00 00 00 00
0010   00 00 00 00 5d f6 e0 e2
```

`f9 be b4 d9` is the magic number (for mainnet),

`76 65 72 61 63 6b 00 00 00 00 00 00` is command (v-e-r-a-c-k),

`00 00 00 00` is payload length (0)

`5d f6 e0 e2` is the checksum of empty data (`first 4 bytes of sha256(sha256("")`)

#### Correctness check

Use `verack` message constructor to produce a message entity. Then use the serializer to turn it into a byte stream. Compare it with the model above. Then use the parser to parse it into an entity and confirm that it has correct magic, command, payload length, and checksum.

#### Reference for verack

https://en.bitcoin.it/wiki/Protocol_documentation#verack

### 3.3 Composing `version` payload

After implementing the simple `verack`, you can start working on the rather complex `version` message.

`version` header has a structure is identical to that of `verack`.

`version` payload is structured as follows:

```
 bytes | content
----------------------------------------------------
  4    | version – protocol version of us (you can use decimal 70015)
  8    | services – our capabilities as a peer (use 1)
  8    | timestamp – time of the message (UNIX style)
 26    | addr_recv – recipient of the message, which is a net_addr structre (see below)
 26    | addr_from – sender, also a net_addr
  8    | nonce – random number (generated by sender)
 var   | user_agent – similar to browser user-agent strings, a var_str (see below)
  4    | start_height – of the last block known to us (use 0 for now)
  1    | relay – whether they should relay new transactions to us (use 1)
```

This is dump of an actual `version` message (header + payload):

```
0000   f9 be b4 d9 76 65 72 73 69 6f 6e 00 00 00 00 00
0010   66 00 00 00 7d 02 12 ce 7f 11 01 00 0d 04 00 00
0020   00 00 00 00 fc 2b 7a 5b 00 00 00 00 0d 04 00 00
0030   00 00 00 00 00 00 00 00 00 00 00 00 00 00 ff ff
0040   4a 67 14 f5 20 8d 0d 04 00 00 00 00 00 00 00 00
0050   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0060   b5 61 03 e7 7f b2 48 21 10 2f 53 61 74 6f 73 68
0070   69 3a 30 2e 31 36 2e 32 2f b1 33 08 00 01
```

Header:

`f9 be b4 d9` is the magic number,

`76 65 72 73 69 6f 6e 00 00 00 00 00` is command (v-e-r-s-i-o-n) ,

`66 00 00 00` is length of payload (102),

`7d 02 12 ce` is checksum of payload (`first 4 bytes of sha256(sha256(the 102 bytes)`)

Payload:

`7f 11 01 00` is sender's protocol version (70015),

`0d 04 00 00 00 00 00 00` is the services provided by the sender,

`fc 2b 7a 5b 00 00 00 00` is timestamp (1534733308, 2018-08-20T02:48:28.000Z)

`0d 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ff ff 4a 67 14 f5 20 8d` is a net_addr structure that describes the recipient, in which:

- `0d 04 00 00 00 00 00 00` are the service bits,
- `00 00 00 00 00 00 00 00 00 00 ff ff 4a 67 14 f5` is the IP address (`74.103.20.245`, encoded into 16 bytes),
- `20 8d` is port (8333. `0x20` is the more significant byte).

`0d 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` is also a net_addr, but of the sender. A probably reason for IP and port being only zeros is that the sender does not have a public IP.

`b5 61 03 e7 7f b2 48 21` is the random nonce.

`10 2f 53 61 74 6f 73 68 69 3a 30 2e 31 36 2e 32 2f` is the user_agent, which is a `var_str`. The initial byte, `0x10` (16) represents the length of the user agent string. The next 16 bytes are the user agent string encoded in ASCII (`/Satoshi:0.16.2/`).

`b1 33 08 00` (537521) is the index of the latest block known to the sender.

`01` is relay flag, which is turned on.

#### Reference for version

https://en.bitcoin.it/wiki/Protocol_documentation#version

### 3.4 Composing `net_addr` structure

`net_addr`, or Network Address, represents a peer and its capabilities.

It has 26 bytes:

```
 bytes | content
-----------------------------------
  8    | services, a bitmap
 16    | IP address
  2    | port
```

IP addresses and port are encoded in **big-endian**.

IPv4 address is [mapped to IPv6 format](https://en.wikipedia.org/wiki/IPv6#IPv4-mapped_IPv6_addresses) – 10 bytes of zeros, 2 bytes of `0xFF`, then the IPv4 address itself. For example, IPv4 `138.68.93.0` would be mapped to IPv6 `::ffff:138.68.93.0`, serialized as:
```
0000 0000 0000 0000 0000 ffff 8a44 5d00
```

#### The (absence of) timestamp

Rather vaguely, the documentation indicates that `net_addr` may contain a preceding "time" field, which is absent in `version` payload. Actually, `net_addr` structure is only used in two types of payloads: `version` and `addr`. In `version`, the `net_addr` data are not preceded with timestamps; in `addr`, there are timestamps. I personally conceptualize that the timestamp is a separate piece of data external to `net_addr`.

Notice: DNS bootstrapping only provides IP addresses, lacking services and port information. The servers would send those information back in a `version` during a handshake.

#### Reference for net_addr

See https://en.bitcoin.it/wiki/Protocol_documentation#Network_address

### 3.5 Composing `var_int` structure

`var_int` of variable-length integers, are an encoding of uint64 integers, so that smaller values are short.

For example, assume that the value of `x` is `0x GG HH II JJ KK LL MM PP` (`GG`, `HH`, and friends could be zeros).

```
value range               | byte representation          | byte count
-----------------------------------------------------------------------
         x < 0xFD         | GG                           | 1
 0xFD <= x < 0xFFFF       | FD GG HH                     | 3
0xFFFF < x <= 0xFFFFFFFF  | FE GG HH II JJ               | 5
0xFFFFFFFF < x            | FF GG HH II JJ KK LL MM PP   | 9
```

The `var_int` parser need to read the first byte, then determines how many bytes to continue reading.

#### Reference for var_int

https://en.bitcoin.it/wiki/Protocol_documentation#Variable_length_integer

### 3.6 Composing `var_str` structure

`var_str`, or variable-length strings, are strings of variable length, with length encoded in `var_int` (i.e. the length itself is of variable length).

```
 bytes | content
-------------------------------------
  var  | length of string, a var_int
  var  | the string itself
```

`user_agent` field in `version` is one such string.

`string` data are not `NULL`-terminated.

#### Reference for var_str

https://en.bitcoin.it/wiki/Protocol_documentation#Variable_length_string

### 3.7 Calculating checksum

Payload checksum is a 4-byte data:
```
checksum = first-4-bytes(sha256(sha256(payload)))
```

### 3.8 Calculating SHA256

SHA256 is a hash function belonging to the SHA2 family.

Bitcoin generally use "double sha256" for hashing: sha256(sha256(data))

#### Reference for SHA256

https://en.wikipedia.org/wiki/SHA-2

### Possible shortcuts

- Assume that `var_int` component of user_agent is always a one-byte `uint8`, because most actual user agent string are short. Unfortunately you still need to handle variable string length.
- Assume small-endianness locally (Intel and AMD CPUs are small-endian).
- Use SHA256 library written by others

## 4. Managing Peers

`TODO`

After handshake, we can ask for peers that replace the ones generated from DNS.
Though you can skip this whole section.

### 4.1 Making `getaddr`

### 4.2 Making `addr`

#### Reference for `addr`

### 4.3 Peer relay

https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#Address_Relay

### 4.3 Managing local peer list

You can implement your own strategy for peer management.

Some strategies used by Bitcoin Core:

1. If we know more than 1000 peers, periodically, old peers (whose last connection (from us or other peers) is older than 14 days) are removed from peer list;
2. Addresses obtained from DNS has a timestamp of 0 and are most likely removed;
3. If we know less than 1000 peers, upon handshake, we send a `getaddr` to a peer to ask for more.

## 5. Initial block download (IBD)

To verify validity of new transactions, we need to be aware of all previous verified transactions. Verified transactions are stored and transported in a format called `block`, which is also the payload format of `block` message. That means to have all the transactions, we need to download all the blocks.

`block` itself has a header, followed by transactions. These block headers are sometimes called just `header`. Do not confuse headers of `block` (which is a type of message payload) with headers of messages. Message headers are 24 bytes with fields like `magic` and `command`, while block payload headers are 80 bytes with fields like `merkle_root` and `timestamp`. A `block` message would start with a message header, followed by `block` payload header, followed by transactions.

The modern model of initial block download is called *headers-first*. We start synchronization with downloading the block headers. Only when we obtain the headers of the whole current blockchain, do we start downloading transactions.

### 5.1 The genesis block

To request block headers from peers, we need to provide a list of hashes of blocks that we already know.

Initially, the program only knows of the genesis block, which is to be hard-coded into the program by you.

For now, you'll only need the hash of the genesis block.

The genesis block on mainnet is:
```
6fe28c0ab6f1b372c1a6a246ae63f74f931e8365e15a089c68d6190000000000 (small-endian)
```

#### Reference for genesis

https://en.bitcoin.it/wiki/Genesis_block

### 5.2 Download block payload headers

Basically, you send a `getheaders` message indicating hashes of your latest known headers. Peers would send you up to 2000 headers in a `headers` message. Then you send a new `getheaders`, with updated header hashes. Until your block height are the same as the peer.

##### 5.2.1 Composing `getheaders`

The structure of `getheaders` is like this:

```
 bytes | content
--------------------------------------------------------------------
   4   | version (use 70015)
  var  | number of hashes that follows, a var_int
  var  | hashes of latest blocks we know
  32   | hash of the last desired block (hash count excludes this)
```

The first `getheaders` request we'll send, with only the genesis block known, is like this:

```
0000   f9 be b4 d9 67 65 74 68 65 61 64 65 72 73 00 00
0010   45 00 00 00 84 f4 95 8d 7f 11 01 00 01 6f e2 8c
0020   0a b6 f1 b3 72 c1 a6 a2 46 ae 63 f7 4f 93 1e 83
0030   65 e1 5a 08 9c 68 d6 19 00 00 00 00 00 00 00 00
0040   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0050   00 00 00 00 00 00 00 00 00 00 00 00 00
```

The first 24 bytes (from `f9 be` to `95 8d`) are message header.

`7f 11 01 00` is our protocol version (70015).

`01` is the count of hashes to are going to provide (1).

`6f e2 ... d6 19 00 00 00 00 00` is the hash of the latest block know to us (i.e. the genesis block).

The remaining zeros indicate that we want as many headers as possible.

##### Reference for getheaders

https://en.bitcoin.it/wiki/Protocol_documentation#getheaders

#### 5.2.2 Parsing `headers`

If your `getheaders` is composed correctly, peers would respond with `headers` message, which contains block headers.

```
 bytes | content
-----------------------------------------------------------------------------------------
  var  | count of headers, a var_int
  var  | block headers, each being [ block header, 80-byte | transaction count, var_int ]
```

`headers` message are longer than messages we handled before. If we request for 2000 headers, the response message would be about 162kb.

##### Reference for `headers`

https://en.bitcoin.it/wiki/Protocol_documentation#headers

#### 5.2.3 About `sendheaders`

Unlike `getheaders`, `sendheaders` is not a request for data. It is an instruction to peers to indicate our preferences for headers over blocks when new blocks are being relayed to us.

#### References for initial block download

https://en.bitcoin.it/wiki/Bitcoin_Core_0.11_(ch_5):_Initial_Block_Download
https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki

### 5.3 Validating headers

`TODO`

Most block validation rules are not applicable to block headers due to insufficient information. 

However, two can be verified:

1. Timestamp, which cannot be two hours ahead of local time, and
2. Block header hash, which needs to be lower than target.

#### 5.3.1 Target calculation

Every 2016 blocks, the target bits are recalculated from the previous 2015 blocks.

#### 5.3.2 Initial (and maximum) target

The target bits in genesis block (`0xffff001d`) is the initial and maximum target.

#### 5.3.3 Target representation

Conceptually, target is a 256-bit integer. However it is stored as a 32-bit float point number.

Some different representations are the same value: `0x1ab90018` and `0x001ab917`

You need to match exactly the target generated by the official implementation. Or the target could slowly drift away and eventually you'll fork.

The official algorithm does not "maximize significant digits". `0xaabb001d` could be the official representation, even if `0x11aabb1c` retains more information.

#### 5.3.4 Difficulty

Difficulty is a concept not necessary for implementation. It is just (MAX_TARGET / nextTarget).

However, sometimes the word `difficulty` is used as a synonym of `target`.

#### 5.3.5 The 2015 off-by-one bug

Basically, when you retarget, you look back by 2015 blocks, rather than 2016 blocks, as would be indicated by the wording. The period of retarget is correct at every 2016 blocks.

For example, after block #2015 (the 2016th block) is generated, you should adjust target.
To calculate the target, you DO NOT use (t2015 - t0), instead, you use (t2015 - t1), ignoring t0.

Similarly, after block #4031 (the 4032th block) is generated, you retarget, using time difference of (t4031 - t2017) (in totaly 2015 blocks), ignoring t2016.

t0, t2016, etc. are never used to target calculation.

https://www.reddit.com/r/btc/comments/7etyqa/satoshis_bitcoin_difficulty_adjustment_bug/dq7iahc/

#### Correction check for target calculation

The first retarget that changes the target happens between
node
00000000984f962134a7291e3693075ae03e521f0ee33378ec30a334d860034b
and
000000004f2886a170adb7204cb0c7a824217dd24d11a74423d564c4e0904967

#### References for targeting and difficulty
https://en.bitcoin.it/wiki/Difficulty
https://en.bitcoin.it/wiki/Target

## 6. Validating transactions and blocks

`TODO`

#### References for validation

https://en.bitcoin.it/wiki/Protocol_rules
https://bitcoin.stackexchange.com/questions/5838/how-is-difficulty-calculated

## 7. Sending transactions

`TODO`

## 8. Mining

`TODO`

https://en.bitcoin.it/wiki/Getblocktemplate#How_to_build_merkle_root

### Correctness check

Mine the genesis block. The actual nonce is `2083236893` (decimal). Another possible nonce is `3197545707`.

Depending on your performance optimization and hardware, it may take you a few dozens of minutes to get a valid nonce. (You can lower the target manually to check that the implementation works.)

## X. Encryption

`TODO`

https://github.com/bitcoin/bips/blob/master/bip-0151.mediawiki

## Appendix

### Conventions

#### Integers

This document uses C-style type labels. `uint32` means "unsigned integer of 32 bits" (0 ~ 4294967295), `int8` means "(signed) integer of 8 bits" (-128 ~ 127). Bytes are assumed to be 8 bits.

#### Number representation

Unless otherwise specified, literal numbers (like `70015`) are decimal and big-endian (like "normal" numbers). For example, `70015` is seventy-thousand and fifteen.

Numbers prefixed with `0x` are hexadecimal, which are small-endian on byte level and big-endian on bit level. For example, the Bitcoin mainnet magic number would be written as `0xF9BEB4D9`, with `0xF9` as the *least* significant byte. Within `0xF9`, `0xF` is the more significant digit: when converted to decimal, `0xF9` = 15 * 16 + 9 = 249.

Data read from dumps follows the Bitcoin endianness (small except for IP address and port).

#### Pronouns
Singular personal pronouns are human; plural are nodes: `I` means the author; `you` means the reader; `we` refers to the software you and I are working on; `they` are other nodes run by other people.

#### Terminology

`Node`s and `peer`s are synonyms. There are programs speaking the Bitcoin protocol. 

Byte streams are a series of bytes.

Data `width` and `length` are the same metric.

#### Source files

C++ file names in this guide refer to source files of the official Bitcoin Core implementation (https://github.com/bitcoin/bitcoin). For example, **chainparams.cpp**
would be https://github.com/bitcoin/bitcoin/blob/master/src/chainparams.cpp.

### Byte-order

Bitcoin is small-endian by default, except when encoding IP addresses and port.

Let's say you have 16-bit integer, `12345` in decimal form (and big-endian). That means the value is
```
(1 * 10^4) + (2 * 10^3) + (3 * 10^2) + (4 * 10^1) + (5 * 10^0)
```

If `12345` is a small-endian form, the value would be calculated as
```
(5 * 10^4) + (4 * 10^3) + (3 * 10^2) + (2 * 10^1) + (1 * 10^0)
```

On the Internet, most documentation about bitcoin uses the *big-endian* notation. Therefore, the hash of the genesis block is commonly referred to as
```
000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f
```

When sent in the wire, the hash should be encoded in *small-endian* as
```
6fe28c0ab6f1b372c1a6a246ae63f74f931e8365e15a089c68d6190000000000
```

Similarly, the default mainnet port `8333` is encoded in big-endian as `0x208d`. If you encode the port in small-endian (which is a mistake), it'll produce `0x8d20`, which when interpreted as big-endian, becomes `36128`. 

Note that small-endian hexadecimal representation is not a letter-to-letter reversal of the big endian representation. Every two letters represents a byte, whose internal order remains big-endian.

In JavaScript (or languages that supports Regex), the big-small representation can be converted with something like this:

```js
`000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f`.match(/.{2}/g).reverse().join('')
```

Wireshark follows byte-order in the packet, which for Bitcoin is mostly small-endian.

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

Combined with Wireshark, [Bitcoin Core](https://bitcoin.org/en/download) acts as a reliable source of well-formed Bitcoin packets.

#### bitcoin.com explorer

I find the "advanced mode" of bitcoin.com most useful for developers among the block explorers (timestamp in UNIX format, target bits in hex, et cetera):

https://explorer.bitcoin.com/btc/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f

#### blockchain.com explorer

While not as useful a web block explorer, blockchain.com can output blocks in both json and hex dump formats:

https://blockchain.info/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f?format=json

https://blockchain.info/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f?format=hex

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

#### Bitcoin Core (the current codebase)

Let me be honest, I am usually lost in the current codebase, and rarely did I ever figure something out from reading the codebase. But this is the ultimate reference.
