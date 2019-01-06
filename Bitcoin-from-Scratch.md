This guide shows how to implement the Bitcoin protocol from scratch.

Its intended readers are programmers who are familiar with the [general ideas of Bitcoin](https://bitcoin.org/bitcoin.pdf) and curious about the implementation details. This document is language-agnostic.

This is a **work in progress** and later chapters contain unfinished drafts. I'll update the guide as I figure out the remaining parts of Bitcoin.

This guide does not try to build a perfect API-level clone of the current reference implementation, which is a moving target, but something that inter-operates with the reference implementation and generally produces expected results. Notably, input sequence, SegWit, are SPV mode omitted.

If you have time, please take a look at [conventions for this guide](#conventions).

## Table of contents

[1. Finding Peers](#1-finding-peers)

[2. Connecting with Peers](#2-connecting-with-peers)

[3. Version handshake](#3-version-handshake)

[4. Managing peer relationship](#4-managing-peer-relatipnship)

[5. Initial block download](#5-initial-block-download-ibd)

[6. Validating block chain](#6-validating-block-chain)

[7. Wallet](#7-wallet)

[8. Mining](#8-mining)

[Appendix](#appendix)
- [Conventions for this guide](#conventions)
- [Byte-order](#byte-order)
- [Useful tools](#useful-tools)
- [Useful references](#useful-references)

## 1. Finding Peers

Bitcoin is a peer-to-peer protocol. It is easier to start implementation with finding peers, which could serve as standards of the protocol. Bitcoin is based on **TCP/IP**: we need peers' **IP addresses** and **ports**.

### 1.0 `mainnet` and other "network"s / "chain"s

There are multiple "networks" (i.e. sets of peers) of nodes running on the Bitcoin protocol. The primary network is called `mainnet`. There are also a `testnet` and a `testnetv3`. Bitcoin programs on `testnetv3` could be the same as the one that runs on `mainnet`, but the nodes on two networks would be working on two block chains. Networks are separated by a few parameters, documented in [chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/chainparams.cpp), including: 
1. "magic number" that prepends every peer-to-peers messages,
2. genesis block, which as a initial hash determines the validity of all other blocks,
3. default port number, and
4. different sets of DNS names (see below).

This guide provides parameters for `mainnet` unless otherwise noted.

### 1.1 Get list of domains for bootstrapping

Bitcoin is a decentralised protocol. For us to join the network, we need a list of the peers. We can request this list from peers, but first we need an initial list of peers to begin with. The primary method to bootstrap a peer list is to resolve a list of hard-coded domain names.

As of August 2018, the bootstrapping domains for `mainnet` are:

```
"seed.bitcoin.sipa.be"
"dnsseed.bluematt.me"
"dnsseed.bitcoin.dashjr.org"
"seed.bitcoinstats.com"
"seed.bitcoin.jonasschnelli.ch"
"seed.btc.petertodd.org"
"seed.bitcoin.sprovoost.nl"
```

### 1.2 Domain resolution

Resolve the bootstrapping domains through standard DNS. The *A* records are **IP addresses** of peers.

As for **port**, we can assume that the nodes listen on `8333`, as they are on `mainnet`. (`testnetv3` uses `18333` by default, for example.)

### 1.3 Correctness check

Connect to the resolved IPs manually on `8333` (say, `telnet 1.2.3.4 8333`). If the connection is successful, you're probably doing it right. Many nodes are not constantly online, though. Try a few to make sure.

If your networking library takes addresses and ports in binary formats, pay attention to [byte-order](#byte-order) of IP addresses and ports. Also, make sure that your firewall/local ISP allow traffic to `8333`.

### 1.4 Possible shortcuts
- Resolve names manually, so that you don't have to code DNS.
- Hard-code peer list in program so that you can avoid touching file IO for save/load.
- Skip IPv6 peers. (~80% of Bitcoin peers are IPv4.)

### 1.5 Reference

https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#DNS_Addresses

[Back to table of contents](#table-of-contents)

## 2. Connecting with peers

After obtaining a list of peers, we need to connect to peers via TCP, we being the client and they being the servers.

Reachable nodes are a scarce resource on the network. Bitcoin Core (our most likely peer) by default only accepts 125 peers. To conserve socket slots for them, we should close the sockets nicely upon exit. If you implement concurrent connections, don't connect to too many peers at the same time (Bitcoin Core maintains at most 8 outgoing connections).

### 2.1 Correctness check

Your networking library would probably notify your program when the TCP connection is established.

Alternatively, use a packet sniffer to check that [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#CONNECTION-ESTABLISHMENT) is performed on the remote 8333 port.

No further communication is expected after TCP handshake, as Bitcoin servers waits for clients to send `version` first (see the [version handshake](#3-version-handshake) chapter).

### 2.2 Possible shortcuts

- Ignore incoming connections (as no one would connect to us yet).
- Connect to only one server at one time, so that you don't need concurrency.
- Skip subnet segregation (you’re not supposed to connect to multiple IPs of the same /16 subnet, to prevent connecting to only malicious nodes).

[Back to table of contents](#table-of-contents)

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

`payload` structure varies from command to command. The following chapters are about `payload` generation.

#### 3.1.1 Parsing and serializing `message`s

Between peers, messages are transmitted as *byte streams*. Upon receiving the bytes, you likely want to convert the bytes into a *memory entity* (such as *struct* or *object*) so that they can be handled natively.

So basically you'll need to write a set of three functions for each type of message payload:
a **constructor**, that creates an entity that represents the payload in memory;
a **serializer**, that turns the entity into byte streams to be sent to wires (or stored in files);
a **parser**, that reads from byte stream and piece together the memory entity.

*Message headers are structured identically for all payloads*. You only need one set of constructor-serializer-parser for message headers.

#### 3.1.2 Handling incoming packets

Here's one way to handle incoming bytes.

When a peer sends some bytes to us, we first check whether the bytes start with the magic number. If so, it should be a message header; if not, it is either a part of payload (if we are expecting payload), or something goes wrong in transmission.

If it is a header, we call the message header parser. It will indicate the length of payload. If length is greater than zero, we save the message header and wait to receive the payload. Depending on the payload size, the peer may take multiple packets to finish sending it to us. The header would also tell us type of the payload, so that we can call the correct parser.

When we receive a number of bytes as specified by the header, we calculate the checksum. If checksum matches, we call the payload parser of the type and use the incoming information.

If transmission goes wrong, we clear the intermediate states and wait for a magic number from the peer agin.

### Reference for `message`
https://en.bitcoin.it/wiki/Protocol_documentation#Message_structure

### 3.2 Making `verack` message

`verack` is only a message header and has no payload: a simple structure suitable as the first to be implemented.

Here is a dump of a `verack` message, which is *identical for any node on the mainnet under any circumstances*.

```
0000   f9 be b4 d9 76 65 72 61 63 6b 00 00 00 00 00 00
0010   00 00 00 00 5d f6 e0 e2
```

`f9 be b4 d9` is the magic number (for mainnet),

`76 65 72 61 63 6b 00 00 00 00 00 00` is command (v-e-r-a-c-k),

`00 00 00 00` is payload length (0)

`5d f6 e0 e2` is the checksum of empty data (first 4 bytes of `sha256(sha256("")`)

#### Correctness check

Use `verack` message constructor to produce a verack object/struct. Then use the serializer to turn it into a byte stream. Compare it with the model above. They need to be identical. Then use the parser to parse it into an entity and confirm that it has correct magic, command, payload length, and checksum.

#### Reference for verack

https://en.bitcoin.it/wiki/Protocol_documentation#verack

### 3.3 Composing `version` payload

After implementing the simple `verack`, you can start working on the rather complex `version` message.

`version` header has a structure is identical to that of `verack`. Its command is "version" and it has a non-zero payload length.

`version` payload is structured as follows (from first byte to last):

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

This is dump of an actual `version` message (header and payload):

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

`66 00 00 00` is length of payload (102 bytes),

`7d 02 12 ce` is checksum of payload (first 4 bytes of `sha256(sha256(the 102 bytes)`)

Payload:

`7f 11 01 00` is sender's protocol version (70015),

`0d 04 00 00 00 00 00 00` are the service bits, signaling senders' capabilities,

`fc 2b 7a 5b 00 00 00 00` is timestamp (decimal 1534733308, or in UTC format, 2018-08-20T02:48:28.000Z)

`0d 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ff ff 4a 67 14 f5 20 8d` is serialization of a net_addr that describes the recipient, in which:

- `0d 04 00 00 00 00 00 00` are the service bits,
- `00 00 00 00 00 00 00 00 00 00 ff ff 4a 67 14 f5` is the IP address (`74.103.20.245`, IPv4 mapped to 16 bytes),
- `20 8d` is port (8333. `0x20` is the more significant byte).

`0d 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` is also a net_addr, but of the sender. A probably reason for IP and port being only zeros is that the sender does not have a public IP.

`b5 61 03 e7 7f b2 48 21` is the random nonce.

`10 2f 53 61 74 6f 73 68 69 3a 30 2e 31 36 2e 32 2f` is the user_agent, which is a `var_str`. The initial byte, `0x10` (16) represents the length of the user agent string. The next 16 bytes are the user agent string encoded in ASCII (`/Satoshi:0.16.2/`).

`b1 33 08 00` (537521) is the index of the latest block known to the sender.

`01` is relay flag, which is turned on.

#### Reference for version

https://en.bitcoin.it/wiki/Protocol_documentation#version

### 3.4 Composing `net_addr` structure

`net_addr`, or Network Address, describes how to connect to a peer and its capabilities.

It has 26 bytes:

```
 bytes | content
-----------------------------------
  8    | services, a bitmap
 16    | IP address
  2    | port
```

IP addresses and port are encoded in **big-endian**.

#### 3.4.1 Encoding IPv4

IPv4 address is [mapped to IPv6 format](https://en.wikipedia.org/wiki/IPv6#IPv4-mapped_IPv6_addresses) – 10 bytes of zeros, 2 bytes of `0xFFFF`, then the IPv4 address itself. For example, IPv4 `138.68.93.0` would be mapped to IPv6 `::ffff:138.68.93.0`, serialized as:
```
0000 0000 0000 0000 0000 ffff 8a44 5d00
```

#### 3.4.2 The (absence of) timestamp

Rather vaguely, the documentation indicates that `net_addr` may contain a preceding "time" field, which is absent in `version` payload.

Actually, `net_addr` structure is only used in two types of payloads: `version` and `addr`. In `version`, the `net_addr` data are not preceded with timestamps; in `addr`, there are timestamps. I conceptualize that the timestamp is a separate piece of data external to `net_addr`.

Notice: DNS bootstrapping only provides IP addresses, lacking `services` and `port` information. The peers would notify us about those information in a `version` during a handshake.

#### 3.4.3 References

https://en.bitcoin.it/wiki/Protocol_documentation#Network_address

### 3.5 Composing `var_int` structure

`var_int`, or variable-length integers, is an encoding of `uint64` integers which saves space for short values.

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

#### 3.5.1 References

https://en.bitcoin.it/wiki/Protocol_documentation#Variable_length_integer

### 3.6 Composing `var_str` structure

`var_str`, or variable-length strings, is a string of variable length, with length encoded in `var_int` (i.e. the length itself is of variable length).

```
 bytes | content
---------------------------------------
  var  | length of string, a var_int
  var  | string, the characters (ASCII)
```

`user_agent` field in `version` is one such string.

`string` data are not `NULL`-terminated.

#### 3.6.1 Reference for var_str

https://en.bitcoin.it/wiki/Protocol_documentation#Variable_length_string

### 3.7 Calculating checksum

Payload checksum is a 4-byte data:
```
checksum = first-4-bytes(sha256(sha256(payload)))
```

#### 3.7.1 Correctness check

Checksum of empty data is `0x5df6e0e2`.

### 3.8 Calculating SHA256

SHA256 is a hash function belonging to the [SHA2 family](https://en.wikipedia.org/wiki/SHA-2).

Bitcoin generally use "double sha256" for hashing: `sha256(sha256(data))`.

### 3.9 Handling incoming handshake messages

`version` and `verack` are sometimes sent in two TCP segments. Sometimes the two messages are combined (`version` followed by `verack`) in one 150-byte segment like this:

```
0000   f9 be b4 d9 76 65 72 73 69 6f 6e 00 00 00 00 00 
0010   66 00 00 00 46 75 c2 48 7f 11 01 00 0d 04 00 00 
0020   00 00 00 00 ac 09 8c 5b 00 00 00 00 00 00 00 00 
0030   00 00 00 00 00 00 00 00 00 00 00 00 00 00 ff ff 
0040   78 e6 81 70 3b 67 0d 04 00 00 00 00 00 00 00 00 
0050   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
0060   a6 dd c3 6a 92 ff b2 8d 10 2f 53 61 74 6f 73 68 
0070   69 3a 30 2e 31 36 2e 30 2f 0a 3c 08 00 01 f9 be 
0080   b4 d9 76 65 72 61 63 6b 00 00 00 00 00 00 00 00 
0090   00 00 5d f6 e0 e2
```

### 3.10 Possible shortcuts

- Assume that `var_int` component of user_agent is always a one-byte `uint8`, because most actual user agent strings are shorter than `0xFD`. Unfortunately you still need to handle variable string length.
- Assume small-endianness locally (Intel and AMD CPUs are small-endian).
- Use a SHA256 function written by others.

[Back to table of contents](#table-of-contents)

## 4. Managing peer relationship

`TODO`

You can skip this chapter except for the Pingpong section.

DNS produces more than 100 peers which are probably enough for some while.

After handshake, we can ask peers for peers that replace peers from DNS.

### 4.1 `ping` and `pong`

A ping-pong mechanism is designed for peers to measure latency with each other.
 
Payload structures of `ping` and `pong` are identical:

```
 bytes | content
---------------------------------------
   8   | nounce, a random byte array
```

`ping` is periodically sent by nodes to their peers. The peers, upon receiving `ping`, are expected to respond with `pong` with identical nounce.

Not that Bitcoin `ping` runs on TCP level, not ICMP level like the commandline `ping`. If we are download blocks from a peer, they may `pong`-respond us **slower** (than an idle peer), simply because they are busy sending us block data we requested.

Older `ping`s and `pong`s do not have any nounce.

https://en.bitcoin.it/wiki/Protocol_documentation#ping
https://en.bitcoin.it/wiki/Protocol_documentation#pong

### 4.2 Making `getaddr`

https://en.bitcoin.it/wiki/Protocol_documentation#getaddr

### 4.3 Making `addr`

https://en.bitcoin.it/wiki/Protocol_documentation#addr

### 4.4 Broadcast ourselves

#### 4.4.1 Getting our own external IP address

Modern Bitcoin Core no longer uses external services. Instead, it uses `getifaddrs`.

### 4.5 Peer relay

https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#Ongoing_.22addr.22_advertisements

https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#Address_Relay

### 4.6 Managing local peer list

You can implement your own strategy for peer management.

Some strategies used by Bitcoin Core:

1. If we know more than 1000 peers, periodically, old peers (whose last connection (from us or other peers) is older than 14 days) are removed from peer list;
2. Addresses obtained from DNS has a timestamp of 0 and are most likely removed;
3. If we know less than 1000 peers, upon handshake, we send a `getaddr` to a peer to ask for more.

### 4.3 Handling `reject`

[Back to table of contents](#table-of-contents)

## 5. Initial block download (IBD)

To verify validity of new transactions, we need to be aware of all previous verified transactions. Verified transactions are stored and transported in a format called `block`, which is also the payload format of `block` message. That means to have all the transactions, we need to download all the blocks.

The modern model of initial block download is called *headers-first*. We start blockchain synchronization with downloading the block headers. Only when we obtain the headers of the whole current blockchain, do we start downloading transactions.

We can know whether we have synchronized with a peer, because peers would send us the height of their best block in `version`.

### 5.0 `block`s and `header`s

`block` and `tx` ("transaction", abbreviated) structures double as (1) payload formats of messages for communication and (2) standalone data formats processed without a message header.

`block` starts with a **block payload header** (or "block header"), which is sometimes just called "header", not to be confused with **message headers**. **Message headers** are 24 bytes, with fields like `magic` and `command`, while **block payload headers** are 80 bytes, with fields like `merkle_root` and `timestamp`. A `block` message would start with a message header, followed by block payload header, followed by count of transactions, then the transactions themselves.

Block headers have gained a somewhat independent status, with its own message formats `getheaders` and `headers`.

### 5.1 The genesis block

To request block headers from peers, we need to provide a list of hashes of blocks that we already know.

Initially, we only knows the genesis block, which is to be hard-coded into the program by you (as [did Satoshi](https://github.com/blaesus/bitcoin-0.0.1/blob/master/src/main.cpp#L1455)).

To request block headers, we only need genesis block's hash, which is (small-endian):
```
6fe28c0ab6f1b372c1a6a246ae63f74f931e8365e15a089c68d6190000000000
```

#### 5.1.1 References

https://en.bitcoin.it/wiki/Genesis_block

### 5.2 Download block headers

To request block headers, we send a `getheaders` message indicating hashes of our latest known headers. In response to `getheaders`, peers would send us up to 2000 headers in a `headers` message. Then we send a new `getheaders`, with updated header hashes. Iterate until our block height is the same as the peer.

##### 5.2.1 Handling `getheaders`

The structure of `getheaders` is like this:

```
 bytes | content
--------------------------------------------------------------------
   4   | version (use 70015)
  var  | count of hashes that follows, a var_int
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

The remaining zeros indicate that we want as many headers as possible in response.

##### 5.2.1.1 Reference for `getheaders`

https://en.bitcoin.it/wiki/Protocol_documentation#getheaders

#### 5.2.2 Handling `headers`

If your `getheaders` is composed correctly, peers would respond with `headers` message, which contains block headers.

`headers` messages are structured like this:

```
 bytes | content
--------------------------------------------------------------------------------------------
  var  | count of headers, a var_int
  var  | block headers, each being [ block header, see below | transaction count, var_int ]
```

`headers` message are longer than messages we handled before. If we request for 2000 headers, the response message would be about 162KB.

###### 5.2.2.1 The `header` structure (i.e. "block header")

Block headers are of a 80-byte structure:

```
 bytes | content
-----------------------------------------------------------------------------------------
   4   | block version
  32   | hash of the previous block (that this block follows)
  32   | merkle root of the transaction tree contained in this block
   4   | timestamp (UNIX style)
   4   | target bits (see below)
   4   | nonce, which is meaning itself, adjusted to mutate hash of the block
```

In this guide, **block header**s always refer to this 80-byte structure. The "81-or-more-byte" structure sent in `headers` message is "block header" followed by transaction count, and the transaction count is not considered part of the header (for example, to calculate hash of a block, only the first 80 bytes of the block is used).

The block header is also the first 80 bytes of a `block`.

##### 5.2.2.2 Reference for `headers`

https://en.bitcoin.it/wiki/Protocol_documentation#headers

#### 5.2.3 Regarding `sendheaders`

Unlike `getheaders`, `sendheaders` is not a request for data. It is an instruction to peers to indicate our preferences for block headers over full blocks when new blocks are being relayed to us. You can ignore this message for now.

### 5.3 Download blocks

After synchronizing block headers with peers, it's time to download the full blocks.

#### 5.3.1 Composing `getdata`

To request block data, we send to peers a `getdata` message, the structure of which is like:

```
 bytes | content
-----------------------------------------------------------------------------------------
  var  | count of inventory vectors, a var_int
  var  | list of interested block (inv_vect structure, see below), 36 bytes each
```

Blocks are identified by hash of its block header. Having download the block headers, we would already know the hashes of the blocks we desire.

Assuming that we need block data of hash `2b313786dc4681ad47068b1619a128f294d0cb8cb6061c000000000000000000`, we issue a `getdata` message like this:

```
0000   f9 be b4 d9 67 65 74 64 61 74 61 00 00 00 00 00
0010   25 00 00 00 b5 48 e1 57 01 02 00 00 00 2b 31 37
0020   86 dc 46 81 ad 47 06 8b 16 19 a1 28 f2 94 d0 cb
0030   8c b6 06 1c 00 00 00 00 00 00 00 00 00
```

- `f9 be` to `e1 57` is the message header.
- `01` means **1** `inv_vect` follows.
- `02 00 00 00`, or `2` in decimal, refers to the type of the object (`2` means `block`, see below).
- `2b 31` to `00 00` is the 32-byte hash of the block.

The reference implementation sends `getdata` requesting one or two blocks at a time.

##### 5.3.1.1 Reference
https://en.bitcoin.it/wiki/Protocol_documentation#getdata

#### 5.3.2 Composing `inv_vect`

`inv_vect`, or inventory vector, is the hash of an object, prefixed with the object's type.

An `inv_vect` looks like this

```
 bytes | content
-----------------------------------------------------------------------------------------
   4   | type of entity (see below)
  32   | SHA256 of the entity
```

The first 4 bytes are `type` of the entity, which could be:
```
    data    | meaning
--------------------------------------------------
 0x00       | undefined
 0x01       | transaction
 0x02       | block
 0x03       | filtered block
 0x04       | compact block
 0x01000040 | transaction, witness
 0x02000040 | block, witness
 0x03000040 | filtered block, witness
```

##### 5.3.2.1 References for `inv_vect`

https://github.com/bitcoin/bitcoin/blob/master/src/protocol.h
https://en.bitcoin.it/wiki/Protocol_documentation#Inventory_Vectors

#### 5.3.3 Handling `block`

The `block` structure is the building block of **block**chain. It is basically a 80-byte header (introduced above), a variable-length integer that specifies how many transaction are in this block, and the transactions themselves, encoded in `tx` format (see below).

```
 bytes | content
-----------------------------------------------------------------------------------------
  80   | block header (see above)
  var  | count of transactions in this block, var_int
  var  | transactions (tx, see chapter on validation)
```

#### 5.3.3.1 Reference for `block`

https://en.bitcoin.it/wiki/Protocol_documentation#block

#### 5.4 Advices on storage and indexing of the blockchain

`TODO`

`local`
This section is local only.

##### 5.4.1 Full nodes and SPV nodes

The minimal data to store locally are the blocks. However, only storing the blocks themselves would make future processing clumsy.

Therefore, you most likely want some "caching" / "indexing".

Here are some suggestions.

##### 5.4.I. A UTXO dictionary

UTXO stands for unspent transaction output. New transactions refer to outputs of previous transaction to extract fund from. Therefore, to verify a new transaction, you need to check whether its outputs exist, and if so, whether the outputs have already been spent earlier in another transaction (this very procedure prevents double-spending). Transaction outputs are referenced in the Outpoint structure, which specifies hash of transaction and index (offset) of output (i.e. "output #3 of transaction abcd0123"). For this checking to be fast enough, you want a dictionary that maps `transaction hash + index` to `availability`.

##### 5.4.II. A block index that stores meta information on blocks

First of all, you most likely want to keep a list of available blocks.

In addition, you may want to cache meta data such as:

A. hash of the block (header), which serves as the identification of the block,
B. height of the block on the chain,
C. positional status of the block (on mainchain, on sidechain, orphan),
D. accumulated Proof-of-Work on the block,
E. data status of the block (only available as a header, or available as a full block)

#### 5.5 References for initial block download

https://en.bitcoin.it/wiki/Bitcoin_Core_0.11_(ch_5):_Initial_Block_Download
https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki
https://en.bitcoin.it/wiki/Block_chain_download

chain.h (index)
AddToBlockIndex in validation.cpp

[Back to table of contents](#table-of-contents)

## 6. Validating block chain

`TODO`

Block and transaction validation can be carried out when initial block download is ongoing, or after the whole blockchain is downloaded.

### 6.0 The criteria of well-formedness and contextual acceptability

I'll use two ideas to regarding validity of a `tx` or `block`: "well-formedness" and "contextual acceptability".

I. Well-formedness of the piece of data, independent of its position in the blockchain; and
II. contextual acceptability: where the transaction or block can be positioned in a position given previous histories.

### 6.1 Validating transactions

#### 6.1.1 Handling `tx`

`TODO`

`tx` describes a "transaction", which is a misnomer: generally, "transactions"s involves multiple parties **exchanging** things (if I buy an apple for one dollar, I give the shopkeeper one dollar and in return the shopkeeper gives me an apple). On the contrary, Bitcoin `tx`s are unidirectional and only send funds; exchanges cannot be described. "Transfer" may be a better name.

Conceptually, a `tx` collects funds generated in "output"s of previous transactions,

The structure of traditional `tx` is like this:

```
 bytes | content
------------------------------------------------------
   4   | version
  var  | number of transaction inputs, var_int
  var  | transaction inputs, tx_in (see below)
  var  | number of transaction outputs, var_int
  var  | transaction outputs, tx_out (see below)
   4   | lock time
```

The structure have been complicated by SegWit. `tx` with SegWit adds three fields to traditional `tx`:

```
 bytes | content
---------------------------------------------------------------------------
   4   | version
   1   | [SegWit-only] SegWit marker
   1   | [SegWit-only] SegWit flag
  var  | number of transaction inputs, var_int
  var  | transaction inputs, tx_in (see below)
  var  | number of transaction outputs, var_int
  var  | transaction outputs, tx_out (see below)
  var  | [SegWit-only] transaction witnesses, tx_witness (see below)
   4   | lock time
```

SegWit marker is `0x00` if SegWit is enabled. This byte differentiates traditional `tx` and SegWit `tx`: traditional `tx` would have number of inputs here, which is never zero.

If SegWit is turned on, SegWit flag is always `0x01`.

Transaction witnesses are one-to-one with transaction inputs, so no separate "witness count" is supplied –– it is just count of transaction inputs.

##### 6.1.1.1 References for `tx`

https://en.bitcoin.it/wiki/Protocol_documentation#tx

### 6.1.2 Handling `tx_in`

`tx_in`, or transaction input, references a previous transaction output, and provides a signature that claims power to use the output; additionally, a `sequence` is attached for advanced features: 

```
 bytes | content
---------------------------------------------------------------------------
  36   | reference to a previous output, outpoint structure (see below)
  var  | length of signature script
  var  | signature script
   4   | sequence
```

#### 6.1.2.1 Handling `outpoint`

A `outpoint` references an output of a transaction, by referring to hash of the desired transaction and index of desired output in the transaction (i.e. offset, for example, the first output would be referred to as index 0):

```
 bytes | content
--------------------------------------------------------------------
  32   | hash of the referenced transaction
   4   | index of desired output in the outputs of the transaction
```

### 6.1.3 Handling `tx_out`

`tx_out` or transaction output makes a certain amount of fund available, and a encryption script that needs certain signature script to solve to utilize the fund.

In a sense, transaction outputs are like prized puzzles, and transaction inputs claim the prizes by answering the puzzles.

```
 bytes | content
----------------------------------------
   8   | value of output
  var  | length of public key script
  var  | public key script
```

#### 6.1.4 Validating a `tx`

What follows is only a subset of all rules used by reference implementation; I consider these rules essential to the transaction system, while other restrictions may be of more pragmatic nature. For a complete list of all criteria, see `tx_verify.cpp`.

**Rule 1. Transaction balance**

1.1 Sum of inputs should be greater than or equal to sum of outputs (except this is the first transaction in a block).

1.2 For the first transaction in a block:
  - sum of inputs + sum of transaction fees from other transactions in the same block + block creation fee >= sum of outputs, where
    - transaction fee of a transaction = sum of transactions' outputs - sum of transactions' inputs
    - block creation fee = `50BTC / (2 ** (blockheight / 210000))`, where `/` means integer division while `**` means power.
    
If sum of inputs is greater than sum of outputs, the additional coins are destroyed.
    
**Rule 2. Input validity**

2.1. Outputs referenced by any input in the transaction must
  (1) exist (created by a previous transaction), and
  (2) not spent (not used in any previous valid transaction).
  
2.2. The combined script of signature script in input and public key script in output must evaluate to true (see section on "Script").

#### 6.1.5 Script

Bitcoin verifies transaction inputs with a stack-based language composed of op-codes (operation codes, like assembly instructions). However, this system has been heavily constrained: while initially more than one hundred op-codes have been defined, many have since been disabled; some, while active, result in immediate failure; signature scripts can only push data and public key script only can only be of two forms, or otherwise the transaction is considered "nonstandard" and would not be mined or relayed by reference implementation.

The system is not named and generally referred to just as "Script".

The series of op-codes will hereby be called "programs".

This system is run when we validate an input of an transaction.

##### 6.1.5.1 Getting the program

Basically, we concatenate the "signature script in transaction input" and "public key script in transaction output" to generate the whole program:

```
[sigscript][OP_CODESEPARATOR][pubkeyScript]
```

##### 6.1.5.2 Parsing the program into stack frames

Script is stack-based. A stack is like an array, except that generally data can only be added to the "tail" of the array (through a "push"), and only the most recently added data is directly available (through a "pop"). Unit of data in stacks is a "frame".

In this guide, stacks are imagined to be built from bottom to top, regardless of the actual memory layout. The "topmost" frame is the last frame pushed into the stack.

Parsing is necessary because a program contains not only op-codes, but also data, which can span multiple bytes.

We scan from the first byte (at offset 0) of the program:
- if the byte is greater than 0 and less than 0x4c, it is a byte that designates the length of data: we continue to read the number of bytes designated by the length byte, and store all the bytes (excluding the length itself) as a frame, and push the frame onto the top of the stack;
- if the byte is 0x4c, 0x4d, or 0x4e, it is an instruction to read a fixed-length bytes of data –– read the next 1, 2, or 4 bytes as length of data, and collect the next bytes as a data frame;
- if the byte is 0 or greater than 0x4b, it is an op-code and should be pushed as a frame onto the top of the stack;
- repeat until all bytes are exhausted.

##### 6.1.5.3 Evaluating the frames

Conceptually, the Script virtual machine may be considered to have an internal "evaluation stack", separate from the input stack formed by parsing the input program.

Procedures to evaluate the frames is as follows:
- Read each input stack frame from the first (the earliest pushed into the stack):
    - if the frame is a data frame, push it into the evaluation stack;
    - if the frame is a op-code frame, execute the op-code;
    
If the input stack is exhausted:
- if the evaluation is also exhausted, then return false;
- else if the topmost frame is all zeros, then return false,
- else, return true.

Op-codes may cause immediate failure (i.e. returning false) before the input stack is exhausted.

To verify "standard" transactions, you need to implement the following op-codes:

- Op-codes between 0x01 and 0x7b that push subsequent bytes as data;
- `OP_DUP`, which duplicates the topmost frame;
- `OP_HASH160`, which replaces the topmost frame with ripemd160(sha256(frame));
- `OP_EQUALVERIFY`, a combination of OP_EQUAL and OP_VERIFY, which
    (1)pops the topmost two frames,
    (2)push their equality as the new topmost frame,
    (3)inspect the topmost frame, and if that frame is falsy, immediately return false; either way, remove the topmost frame;
- `OP_CHECKSIG`, which takes the topmost two frames as signature and public key, and validate the signature (see below).

If you like the node to be able to verify all transactions currently on `mainnet` from genesis, you need to implement at least the following op-codes in addition:

- `OP_NOP`
- `OP_2DUP`
- `OP_NOP`
- `OP_DROP`
- `OP_NIP`
- `OP_SHA256`
- `OP_HASH256`
- `OP_SHA1`
- `OP_RIPEMD160`
- `OP_0`
- `OP_1`, `OP_2`, ..., `OP_16`
- `OP_CHECKMULTISIG`
- `OP_NOP1`
- `OP_NOP2`, which has been redefined as `OP_CHECKLOCKTIMEVERIFY`
- `OP_NOP3`, which has been redefined as `OP_CHECKSEQUENCEVERIFY`
- `OP_EQUAL`
- `OP_MIN`
- `OP_SIZE`
- `OP_IF`
- `OP_NOTIF`
- `OP_ELSE`
- `OP_ENDIF`
- `OP_RETURN`
- `OP_ADD`
- `OP_SUB`
- `OP_1SUB`
- `OP_GREATERTHAN`
- `OP_LESSTHAN`
- `OP_NUMEQUAL`
- `OP_VERIFY`
- `OP_NEGATE`
- `OP_DEPTH`
- `OP_SWAP`
- `OP_1ADD`
- `OP_BOOLOR`
- `OP_BOOLAND`
- `OP_1NEGATE`
- `OP_ABS`
- `OP_WITHIN`
- `OP_TOALTSTACK`
- `OP_FROMALTSTACK`
- `OP_CHECKSIGVERIFY`
- `OP_PICK`
- `OP_ROLL`
- `OP_TUCK`
- `OP_ROT`
- `OP_NOT`
- `OP_RESERVED`
- `OP_VER`
- `OP_VERIF`
- `OP_VERNOTIF`
- `OP_RESERVED1`
- `OP_RESERVED2`

A complete list of op-codes (names and bytes) is available in `script.h`.

##### 6.1.5.4 OP_CHECKSIG

`OP_CHECKSIG` is the op-code at the core of standard signature verification.

Basically, you want to evaluate something like `ecdsa_verify(message, signature, public_key)`, i.e., verifying that, the `message`, when signed by a private key associated with the `public_key`, generates the `signature`. Here is how these components are computed.

###### I. ecdsa_verify

This is a function that verifies signatures of elliptic curve. If you are not writing this function by hand, be sure that the third party library supports the DER-encoding of public key used by Bitcoin (which used OpenSSL).

###### II. message

The message is the current transaction (in which the input being validated resides), but modified and hashed.

(1) We need to obtain the "hashtype", which is the last byte of the second-topmost frame. The hashtype determines the "mode of verification".

(2) We deep-clone the tx that we are verifying, and modify the clone with the following procedures.

A. Clear each input scripts of the tx (setting all bytes to zero and length to zero).

B. Create a **subscript**.

B1. Conceptually, start with the script, which is `[sigscript][OP_CODESEPARATOR][pubkeyScript]`,

B2. If we are generating subscript, we encounter `OP_CHECKSIG`, most likely in `[pubkeyScript]`:

`[sigscript][OP_CODESEPARATOR][OP_FOO][OP_BAR][OP_CHECKSIG][OP_BAZ]`

B3. We trace starting from the `OP_CHECKSIG` to start of the program, and find the closet `OP_CODESEPARATOR`

B4. The subscript starts from the op-code after the `OP_CODESEPARATOR` to the end of the script:

```
[OP_FOO][OP_BAR][OP_CHECKSIG][OP_BAZ]
```

B5. Remove other `OP_CODESEPARATOR`s in the subscript (this is possible because there may be `OP_CODESEPARATOR` after `OP_CHECKSIG`).

Generally, subscript is identical to public key script. However, this does not always hold true in the main chain.

C. Put the subscript into the signature script of the input that is being verified.

D. Further modify txCopy according to hashtype.

D1. if SIGHASH_ALL, do nothing.

D2. if SIGHASH_NONE:
  
  D2.I set outputs length to 0,

  D2.II set sequence of all input *except the current input* to 0.

(3) Serialize TxCopy to a string. Then append to the string 4 bytes of hashtype (small-endian).

(4) Double-SHA256 the string. The hash is the message to be examined by signature verification.

###### III. signature

Signature is the second-topmost frame, excluding the last byte (which is the hashtype, see above).

Signature is encoded in DER format. If you are passing the signature to third-party libraries that accept DER format, parsing and serializing DER is not necessary.

An elliptic-curve signature encoded in DER format is like this:

```
 bytes | content
---------------------------------------------------------------------------
   1   | sequence
   1   | length
  var  | r, signature_component structure (see below)
  var  | s, signature_component structure (see below)
```

The signature_component structure is like this:
```
 bytes | content
---------------------------------------------------------------------------
   1   | type
   1   | length
  var  | data
```

If you use OpenSSL (like Bitcoin), be aware that `ECDSA_verify()` in recent versions (at least after 2015) is not entirely compatible with the version used by early Bitcoin. Specifically, signature components pairs ("r"s and "s") may have incorrect numbers of preceding zeros, which you may need to insert or remove yourself. The rule is that if the initial non-zero byte (in binary format) starts with a `1`, one and exactly one zero need to be present before the it; if not, no preceding zeros should exist.

###### IIII. public_key

The whole of the topmost frame is the data of public key. The public key uses elliptic curve `secp256k1`. 

Public key is encoded in two possible formats, uncompressed (65-bytes) or compressed (33-bytes).

Uncompressed:

```
[flag][x][y]
```

`flag` is one byte, `0x04`, `0x06` or `0x07`. `x` and `y` are both 32-byte integers representing coordinates of a point.

Compressed:

```
[flag][x]
```

`flag` is `0x02` or `0x03`. `x` is a 32-byte coordinate. `y` can be calculated from `x`, as the point must fall on `secp256k1` curve.

Sometimes prefixes are not in the range mentioned above. Most likely this is people trying to insert arbitrary data into the blockchain. Before Bitcoin Core 0.17, invalid public keys are allowed in the transaction. It is now considered non-standard.

###### V. Correctness check

You need to prevent two types of errors: false-positives (invalid transactions considered valid) and false-negatives (valid transactions considered invalid).

If you downloaded the blockchain from peers (not from a single source), you most likely obtained the "correct" transactions in the blocks, validated by Bitcoin Core. So, if your program considers a transaction invalid, probably it's a bug, not that someone is feeding you invalid data.

Debugging signature verification is difficult: you either get it right, or not; if not, there is little information except that the signature doesn't match. When that happens, you can check `message`, `public_key`, and `signature` separately. `message` (and especially `subscript`) is the most likely culprit.

####### VI. References for OP_CHECKSIG

https://en.bitcoin.it/wiki/Script

https://en.bitcoin.it/wiki/OP_CHECKSIG

#### 6.1.6 References for transaction validation

concensus/tx_verify.cpp

### 6.2 Validating blocks

### 6.2.1 Validating proof of work

`TODO`

The proof of work concept works like this:
1. When nodes want to make payments, they broadcast the transactions to peers, who relay them to peers they know of;
2. Some nodes may choose to be a "miner", which collects transactions and packs them into a `block`;
4. `block` header contains a field called `nonce` which can be anything, enabling the hash of the block header to change without changing the transactions;
5. For the block to be accepted by all peers, hash of the block header needs to lower than a "target".
6. The "target" for a specific block is determined by the time it took the miners to generate the previous blocks;
7. The ideal interval is one block every 10 minutes;
8. If blocks are mined too fast, the target is lower to make mining more difficult; if blocks are mined too slowly, the target is lower.

The hash of a block header is `sha256(sha256(header))`. To validate its proof of work, we need to calculate its target.

#### 6.2.2.1 Representation of target

Conceptually, target is a 256-bit integer. It is stored in block header as a 32-bit floating point number. The conversion is lossy, of course.

Target is often referred to as `bits` and `nBits`.

In Bitcoin Core and many block explorers, the 32-bit float form of target is used as an 32-bit integer (uint32), displayed like `486604799`. This form is not directly useful for implementation. You can freely think of target as a four-byte structure.

##### 6.2.2.1.1 32-bit float to 256-bit integer

Take the target of the genesis block (`0xffff001d`) as an example.

It should be read as a floating point number, whose mantissa is `0xffff00` and width of the whole integer is `0x1d` (29 bytes). When calculating its value, we need to substract width of mantissa (`3`) from the total width.

In other words (`**` meaning power),
```
  (32-bit-float)  0xffff001d
= (hexadecimal)   0xffff00 * ((2 ** 8) ** (0x1d - 3))
= (decimal)       65535    * ((2 ** 8) ** (  29 - 3))
= (deciaml)       26959535291011309493156476344723991336010898738574164086137773096960
```

##### 6.2.2.1.2 256-bit integer to 32-bit float

Converting 256-bit integer to the 32-bit float format is quite tricky, and I'll cite the Bitcoin Core implementation (nCompact is the 32-bit form; this is the 256-bit form):

```c++
    int nSize = nCompact >> 24;
    uint32_t nWord = nCompact & 0x007fffff;
    if (nSize <= 3) {
        nWord >>= 8 * (3 - nSize);
        *this = nWord;
    } else {
        *this = nWord;
        *this <<= 8 * (nSize - 3);
    }
```

Some different 32-bit forms are the same 256-bit values: `0x1ab90018` and `0x001ab917`

The official algorithm does not "maximize significant figures". `0xaabb001d` could be the official representation, even if `0x11aabb1c` retains more information about the 256-bit integer.

#### 6.2.2.2 Retargeting

Every 2016 blocks, the target is recalculated. The recalculation is called "retarget". Between retargets, blocks just use the target of the previous block.

The formula of retarget is:

```
new_target = old_target * actual_timespan / desired_timespan
```

`actual_timespan` is the time to mine previous 2015 blocks (yes, not 2016).

`desired_timespan` is two weeks in sections (1209600).

For example, after block 2015 (the 2016th block) is generated, we do a retarget. The new target is:
```
new_target = old_target * (t2015 - t0) / 1209600.
```

(`t2015` is the timestamp on block 2015. `t0` is the timestamp on block 0.)

`t2015 - t0` is the time *after* block 0 is mined and before block 2016 is made. In other words, `(t2015 - t0)` only add the time to mine block 1, block2, ..., and block 2015, ignoring the time to mine block 0 itself.

The target in genesis block (`0xffff001d`) is the initial target. It is also the maximum target: if our calculation produces a greater target, set to `0xffff001d` itself in stead.

If target lowers to more than 1/4 of its previous value, or grows to more than 4 times the original value, cap the change at 1/4 or 4 in stead.

#### 6.2.2.3 The 2015 off-by-one "bug"

The intention was probably to include the previous 2016 blocks, rather than 2015. But due to a off-by-one bug, Bitcoin started to calculated actual timespans like that and never changes. We also need to calculate timespans in exactly this manner, or our targets would drift off.

#### 6.2.2.4 Difficulty

Difficulty is a concept for humans, not necessary for implementation. It is just (INITIAL_TARGET / target).

Sometimes the word `difficulty` is used as a synonym of `target`.

#### 6.2.2.5 Correction check

The first retarget that actually changes the target happens between
block hash
[4b0360d834a330ec7833e30e1f523ee05a0793361e29a73421964f9800000000](https://explorer.bitcoin.com/btc/block/00000000984f962134a7291e3693075ae03e521f0ee33378ec30a334d860034b)
and
[674990e0c464d52344a7114dd27d2124a8c7b04c20b7ad70a186284f00000000](https://explorer.bitcoin.com/btc/block/000000004f2886a170adb7204cb0c7a824217dd24d11a74423d564c4e0904967)

The new target is `6ad8001d`.

#### 6.2.2.6 References for targeting and difficulty
https://en.bitcoin.it/wiki/Difficulty
https://en.bitcoin.it/wiki/Target

### 6.3 Validating block headers

Most block validation rules cannot be applied to block headers due to insufficient information. 

However, two pieces of data can be validated with headers only:

1. Timestamp (block rules #5 and #13)
2. Proof of work (block rules #4 and #12)

### 6.4 Determining the chain

Initially, the longest chain prevails. Currently, you need to calculate proof of each block.

https://en.bitcoin.it/wiki/Protocol_rules
https://bitcoin.stackexchange.com/questions/5838/how-is-difficulty-calculated
GetBlockProof in chain.cpp

### 6.5 Intra-block transaction dependencies

Transactions may depend on transactions in the same block, specifically:

The first transaction (which contains a coinbase input) depends on all following transactions for the residues (sum of inputs minus sum of outputs) they generate as transaction fees. The first block with such behaviour is [00000000d50a3cd05e451166e5f618c76cc3273104608fe424835ae5c0d47db9](https://btc.com/00000000d50a3cd05e451166e5f618c76cc3273104608fe424835ae5c0d47db9), of which the first transaction outputs 52.01 BTC, from 50 BTC block creation fee and 2.01 transaction fee contributed by other transactions in the block.

Subsequent transactions may dependent on transactions before them in the same block. For example, in block [000000005a4ded781e667e06ceefafb71410b511fe0d5adc3e5a27ecbec34ae6](https://btc.com/000000005a4ded781e667e06ceefafb71410b511fe0d5adc3e5a27ecbec34ae6) (big endian), the third transaction depends on the second: outputs of `28204cad1d7fc1d199e8ef4fa22f182de6258a3eaafe1bbe56ebdcacd3069a5f` are utilized as inputs in `6b0f8a73a56c04b519f1883e8aafda643ba61a30bd1439969df21bea5f4e27e2 `.

Transactions in blocks are strictly ordered by order of appearance.

[Back to table of contents](#table-of-contents)

## 7. Wallet

`TODO`

The "wallet" features are essentially the interface for a human to interact with the blockchain.

### 7.1 Generating new addresses

Bitcoin addresses runs on Elliptic-curve digital signature algorithms. Fund is sent to "addresses", which are public keys. Owner keep the private keys to maintain control.

#### 7.1.1 Generating private keys

https://en.bitcoin.it/wiki/Private_key

#### 7.1.2 Encoding private keys into WIP

https://en.bitcoin.it/wiki/Wallet_import_format

### 7.1.3 Translating private keys to public keys

### 7.1.4 Representing public keys

https://en.bitcoin.it/wiki/Address

### 7.1.5 Base58

Base58 is an ASCII encoding for binary data customized for Bitcoin.

Its alphabet is this: 
```
"123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz"
```

### 7.2 Getting balance for some identity

### 7.3 Issuing new transaction

https://bitcoin.stackexchange.com/questions/3374/how-to-redeem-a-basic-tx

## 8. Mining

`TODO`

https://en.bitcoin.it/wiki/Getblocktemplate#How_to_build_merkle_root

### 7.1 Correctness check

Re-mine the genesis block. The actual nonce is `2083236893`. Another possible nonce is `3197545707`.

Depending on your code and hardware, mining the genesis block may take a few minutes. (You could relax the initial target manually to check that the implementation works.)

[Back to table of contents](#table-of-contents)

## X. Encryption

`TODO`

https://github.com/bitcoin/bips/blob/master/bip-0151.mediawiki

[Back to table of contents](#table-of-contents)

## Appendix

### Conventions

#### Correctness check and shortcuts

Most chapters end with a *correctness check* section, which outlines methods to check that your implementation is correct, and a *shortcuts* section, which lists optional features that you don't have to implement immediately.

#### Integers

This document uses C-style type labels for integers. `uint32` means "unsigned integer of 32 bits" (0 ~ 4294967295), `int8` means "(signed) integer of 8 bits" (-128 ~ 127).

Bytes are assumed to be 8 bits.

#### Number representation

Literal numbers (like `70015`) are decimal and big-endian (like "normal" numbers). For example, `70015` is seventy-thousand and fifteen.

Numbers prefixed with `0x` are hexadecimal, which are small-endian on byte level and big-endian on bit level. For example, the Bitcoin mainnet magic number would be written as `0xF9BEB4D9`, with `0xF9` as the *least* significant byte. Within `0xF9`, `0xF` is the more significant digit: when converted to decimal, `0xF9` = 15 * 16 + 9 = 249.

Data from packet dumps follows the Bitcoin byte-order (small endian except for IP address and port).

#### Pronouns

Singular personal pronouns are human; plural are programs: `I` means the author; `you` means the reader; `we` refers to the software you and I are working on; `they` are other nodes run by other people.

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

The big-small representation can be converted for convenience like this:

```
// JavaScript
`000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f`.match(/.{2}/g).reverse().join('')

# Python
line = "000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f"
''.join(reversed([line[i:i+2] for i in range(0, len(line), 2)]))
```

Wireshark follows byte-order in the packet, which for Bitcoin is mostly small-endian.

See https://en.wikipedia.org/wiki/Endianness for more information.

### Useful tools

#### WiredShark

Wireshark is a packet sniffer, with a built-in "dissector" for Bitcoin packets that tells you exactly what each byte means.

The release on the [official website](https://www.wireshark.org/) is quite old as of writing, and the dissector cannot handle new packets such as `sendcompt`. I put together a [newer dissector](https://github.com/blaesus/bitcoin-wireshark) based on (https://github.com/jnewbery/bitcoin-wireshark) that does handle the new packets.

If you're building WireShark on macOS, try this guide:
https://wiki.wireshark.org/BuildingAndInstalling#macOS

#### Bitcoin Core (the official implementation)

Combined with Wireshark, [Bitcoin Core](https://bitcoin.org/en/download) acts as a reliable source of well-formed Bitcoin packets.

#### Block explorers

I find the these more useful for developers among the block explorers:

(Human formats)

https://btc.com/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f
https://explorer.bitcoin.com/btc/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f

(Machine formats)

https://blockchain.info/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f?format=json
https://blockchain.info/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f?format=hex

#### Python

Python natively supports integers of arbitrary precision and hexadecimal literals, which come in handy for debugging computations.

### Useful references

#### Bitcoin 0.0.1

Bitcoin 0.0.1 is the first version of Bitcoin released by Satoshi. This is not the first commit of [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin), which was already 0.1.5.

I made a mirror of Bitcoin 0.0.1: https://github.com/blaesus/bitcoin-0.0.1

While flawed and bugged, the codebase is small at ~14kLOC.

#### Bitcoin Wiki

https://en.bitcoin.it/wiki/Main_Page

The Bitcoin Wiki is usually quite thorough and accurate, especially regarding foundational features. On newer features and updates of the protocol, however, the wiki is sometimes convoluted and lacking. As natural to a community-contributed wiki, terminology and definitions are not always consistent.

#### Bitcoin StackExchange

https://bitcoin.stackexchange.com/

A useful companion to the Bitcoin Wiki. When there is a QA on a specific topic, Bitcoin.SE is often clearer and more insightful than Bitcoin Wiki.

#### Bitcoin Core codebase

By [definition](https://en.bitcoin.it/wiki/Protocol_documentation), (the current) [Bitcoin Core](https://github.com/bitcoin/bitcoin) implementation is the ultimate reference for the Bitcoin protocol.

#### Bitcoin 0.11 Documentation

[Link](https://en.bitcoin.it/wiki/Bitcoin_Core_0.11_(ch_1):_Overview)
