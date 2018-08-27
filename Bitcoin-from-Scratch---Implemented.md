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

## 3. Version handshake

To carry out any communication, two peers first need to shake hands to confirm acceptance of each others' protocol version. The handshake is performed by client and server sending `version` and `verack` messages to each other in this manner:

```
client->server: version
server->client: verack, version
client->server: verack
```

### 3.1 Composing `message`s

Bitcoin nodes converse with each other in a format called `message`.

A `message` starts with a `header`, which is usually followed by a `payload`.

Message Header is 24-byte wide:
```
bytes | content
------------------------------------
  4   | magic number,
 12   | command (ascii encoded, null-padded), 
  4   | payload length,
  4   | payload checksum (First 4 bytes of sha256(sha256(payload)),
```

`payload` structure varies from command to command. The following sections are about `payload` generation.

### Parsing and Serialization

For each message type, there are two formats: you'll need *byte streams* to communicate with peers and you'll need *memory entities* (such as `struct` or `object`) to operate locally.

So basically you'll need to write a set of three functions for each type of payload:
a constructor*, that creates an entity that represents the payload in memory;
a *serializer*, that turns the entity into byte streams to be sent to wires / stored in files;
a *parser*, that reads from byte stream and piece together the memory entity.

The three functions are also needed for message headers (which are shared across different commands).

When receiving a byte stream, first the message header parser is called to determine its command. Then the payload parser is called to reload the payload (if there is one).

### Reference
https://en.bitcoin.it/wiki/Protocol_documentation#Message_structure

### 3.2 Composing `verack` message

verack is simple and more suitable as the first messgage to implement. It has only a message header and no payload.

Here is a dump of a `verack` message, which is identical for any node on the mainnet.

```
0000   f9 be b4 d9 76 65 72 61 63 6b 00 00 00 00 00 00
0010   00 00 00 00 5d f6 e0 e2
```

`f9 be b4 d9` is the magic number (for mainnet),

`76 65 72 61 63 6b 00 00 00 00 00 00` is command (v-e-r-a-c-k),

`00 00 00 00` is payload length (0)

`5d f6 e0 e2` is the checksum of empty data (sha256(sha256(""))

## Correctness check

Use `verack` message maker to produce a message entity. Use the serializer to turn it into a byte stream. Check that it is identical to above. Then use the parser to parse it into an entity and confirm that it has correct magic, command, payload length, and checksum.

## Reference
https://en.bitcoin.it/wiki/Protocol_documentation#verack

### 3.3 Composing `version` payload

Structure of a `version` payload is as follows:

```
 bytes | content
----------------------------------------------------
  4    | version – protocol version of us (70015 is the newest as of August 2018)
  8    | services – bits to signal capability of us
  8    | timestamp – time of the message
 26    | addr_recv – recipient of the message, which is a net_addr structre (see below)
 26    | addr_from – sender, also a net_addr
  8    | nonce – random number
 var   | user_agent – similar to browser user-agent strings, a var_str (see below)
  4    | start_height – of the last block known to us (when in doubt, set to 0)
  1    | relay – whether they should relay new transactions to us (when in doubt, set to 1)
```

This is dump of an actual `version` message (header+payload):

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

`66 00 00 00` is payload length (102),

`7d 02 12 ce` is checksum of payload

Payload:

`7f 11 01 00` is sender's protocol version (70015),

`0d 04 00 00 00 00 00 00` is the services provided by the sender,

`fc 2b 7a 5b 00 00 00 00` is timestamp (1534733308, 2018-08-20T02:48:28.000Z)

`0d 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ff ff 4a 67 14 f5 20 8d` is a net_addr structure that describes the recipient, in which:

- `0d 04 00 00 00 00 00 00` are the service bits,
- `00 00 00 00 00 00 00 00 00 00 ff ff 4a 67 14 f5` is the IP address (74.103.20.245, encoded into 16 bytes),
- `20 8d` is port (8333. 0x20 is the more significant byte).

`0d 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` is also a net_addr, but about the sender. Except for service bits, IP and port are zeros possibly because the sender does not have a public IP.

`b5 61 03 e7 7f b2 48 21` is the random nonce

`10 2f 53 61 74 6f 73 68 69 3a 30 2e 31 36 2e 32 2f` is the user_agent, which is a `var_str`. The initial byte, `0x10` (16) represents the length of the user agent string. The next 16 bytes are the user agent encoded in ASCII ("/Satoshi:0.16.2/").

`b1 33 08 00` is the block height.

`01` is relay flag, which is turned on.

#### Reference
https://en.bitcoin.it/wiki/Protocol_documentation#version

### Composing `net_addr` structure

`net_addr`, or Network Address, represents a peer and its capabilities.

It has 26 bytes:

```
 8-byte services
16-byte IP address
 2-byte port
```

IP addresses and port are encoded in big-endian. IPv4 address is [mapped to IPv6 format](https://en.wikipedia.org/wiki/IPv6#IPv4-mapped_IPv6_addresses) – 10 bytes of zeros, 2 bytes of `0xFF`, then the IPv4 address itself.
For example, IPv4 `138.68.93.0` would be mapped to IPv6 `::ffff:138.68.93.0`, serialized as:
```
0000 0000 0000 0000 0000 ffff 8a44 5d00
```

#### The (absence of) timestamp

Rather vaguely, the documentation indicates that `net_addr` may contain a preceding "time" field, which is absent in `version` payload. Actually, `net_addr` structure is only used in two types of payloads: `version` and `addr`. In `version`, the `net_addr` data are not preceded with timestamps; in `addr`, there are timestamps. I personally conceptualize that the timestamp is a separate piece of data external to `net_addr`.

Notice that,  DNS bootstrapping only provides IP addresses, lacking services and port information. The servers would send those information back in a `version` during a handshake.

See https://en.bitcoin.it/wiki/Protocol_documentation#Network_address

### Composing `var_int` structure

`var_int` of variable-length integers, are an encoding of uint64 integers, so that smaller values are short.

The protocol documents this fairly well:

Assume that the actual value `x` is `0x GG HH II JJ KK LL MM PP` (it can be shorter with less bytes).

```
value range               | byte representation          | byte count
-----------------------------------------------------------------------
         x < 0xFD         | GG                           | 1
 0xFD <= x < 0xFFFF       | FD GG HH                     | 3
0xFFFF < x <= 0xFFFFFFFF  | FE GG HH II JJ               | 5
0xFFFFFFFF < x            | FF GG HH II JJ KK LL MM PP   | 9
```

The `var_int` parser need to read the first byte to determine how to interpret the following bytes.

See https://en.bitcoin.it/wiki/Protocol_documentation#Variable_length_integer

### Composing `var_str` structure

`var_str`, or variable-length strings, are strings of variable length, with length encoded in `var_int`.

```
variable-width length, a var_int
variable-width data, the string
```

`user_agent` field in `version` is one such string.

string data are not `NULL`-terminated, size having been indicated by the `length` field.

See https://en.bitcoin.it/wiki/Protocol_documentation#Variable_length_string

#### SIDE: Why is it so complicated just to shake hand?

Because you are late.

`version` payload used to be simple in Satoshi's age: a 46-byte fixed width payload (the first four fields).

Subsequently, more fields are added to the payload. Most amazingly, two men, whose name I shall refrain from mentioning, felt that fixed-width payloads were for kids and added the user-agent field to `version`, to advertise node's software type. As mentioned above, the `user_agent` is a string of variable length, the length of which has variable width itself.

### Possible shortcuts

- Use SHA256 library written by others
- Assume that `var_int` component of user_agent is always a one-byte `uint8`, because most actual user agent string are short. Unfortunately you still need to handle variable string length.
- Assume small-endian locally (Intel and AMD CPUs are small-endian).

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

## 5. Initial block download (IBD)

To use the blockchain, we need to have all the blocks. The modern model of initial block download is called *headers-first*. We start synchronization with downloading the block headers (not to be confused with message headers). Only when we obtain the headers of the whole current blockchain, do we start downloading transactions.

First, you have a hard-coded genesis block.

### 5.1 Download headers

#### Composing `getheaders`

The first `getheaders` request we would want to send, having only genesis block, is like this:

```
0000   f9 be b4 d9 67 65 74 68 65 61 64 65 72 73 00 00
0010   45 00 00 00 84 f4 95 8d 7f 11 01 00 01 6f e2 8c
0020   0a b6 f1 b3 72 c1 a6 a2 46 ae 63 f7 4f 93 1e 83
0030   65 e1 5a 08 9c 68 d6 19 00 00 00 00 00 00 00 00
0040   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0050   00 00 00 00 00 00 00 00 00 00 00 00 00
```

#### Analysing `headers`

If you are doing it right, you should be receiving `headers` response.

#### `sendheaders`

Unlike `getheaders`, `sendheaders` is not a request for data. It is an instruction to peers to indicate our preferences for relayed data.

#### References

https://en.bitcoin.it/wiki/Bitcoin_Core_0.11_(ch_5):_Initial_Block_Download
https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki

### 5.2 Verifying blocks and transactions

https://en.bitcoin.it/wiki/Protocol_rules
https://bitcoin.stackexchange.com/questions/5838/how-is-difficulty-calculated

#### Target

Some different representations are the same value: `0x1ab90018` and `0x001ab917`

You probably want to use OpenSSL's implementation of BIGNUM, as did the official implementation (see https://github.com/blaesus/bitcoin-0.0.1/blob/master/src/main.cpp#L685). You need to match exactly the target generated by the official implementation. Or the target could slowly drift away and eventually you'll fork.

The official algorithm does not "maximize significant digits". `0xaabb001d` could be the official representation, even if `0xaabbcc1e` retains more information.

#### The 2015 off-by-one bug

Basically, when you retarget, you look by 2015 blocks, rather than 2016 blocks, as would be indicated by the wording. However, the period of retarget correct at every 2016 blocks.

For example, after block #2015 (the 2016th block) is generated, you should adjust target.
To calculate the target, you DO NOT use (t2015 - t0), instead, you use (t2015 - t1), ignoring t0.

Similarly, after block #4031 (the 4032th block) is generated, you retarget, using time difference of (t4031 - t2017) (in totaly 2015 blocks), ignoring t2016.

t0, t2016, etc. are never used to target calculation.

https://www.reddit.com/r/btc/comments/7etyqa/satoshis_bitcoin_difficulty_adjustment_bug/dq7iahc/

### Correction check

The first retarget that changes the target happens between
node
00000000984f962134a7291e3693075ae03e521f0ee33378ec30a334d860034b
and
000000004f2886a170adb7204cb0c7a824217dd24d11a74423d564c4e0904967

### References
https://en.bitcoin.it/wiki/Difficulty
https://en.bitcoin.it/wiki/Target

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

Humans in most context use big-endian.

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