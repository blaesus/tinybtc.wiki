This guide shows how to implement the Bitcoin protocol from scratch.

Its intended readers are programmers who are familiar with the general ideas of Bitcoin and curious about the implementation details. This document is language-agnostic.

## Conventions

### Integers

This document uses C-style type labels. `uint32` means "unsigned integer of 32 bits" (0 ~ 4294967295), `int8` means "(signed) integer of 8 bits" (-128 ~ 127). Bytes are assumed to be 8 bits.

### Number representation

Unless otherwise specified, literal numbers (like `70015`) are decimal and big-endian (like "normal" numbers). For example, `70015` is seventy-thousand and fifteen.

Numbers prefixed with `0x` are hexadecimal, which are small-endian on byte level and big-endian on bit level. For example, the Bitcoin mainnet magic number would be written as `0xF9BEB4D9`, with `0xF9` as the *least* significant byte. Within `0xF9`, `0xF` is the more significant digit: when converted to decimal, `0xF9` = 15 * 16 + 9 = 249.

Data read from dumps follows the Bitcoin endianness (small except for IP address and port).

### Pronouns
Singular personal pronouns are human; plural are nodes: `I` means the author; `you` means the reader; `we` refers to the software you and I are working on; `they` are other nodes run by other people.

### Terminologies

`Node`s and `peer`s are synonyms. There are other programming speaking the Bitcoin protocol. Byte streams are a series of bytes.

## 1. Finding Peers

It is easier to implement the Bitcoin protocol when you have peers running to protocol to test with.

As Bitcoin is based on TCP/IP: we need the **IP addresses** and **ports** to connect with other nodes.

### 1.1 Get list of bootstrap domains

One such list can be found in Bitcoin core's [chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/chainparams.cpp). (Search for `vSeeds.emplace_back`)

As of 20 August 2018, the list is:

```c
{
        "seed.bitcoin.sipa.be",
        "dnsseed.bluematt.me",
        "dnsseed.bitcoin.dashjr.org",
        "seed.bitcoinstats.com",
        "seed.bitcoin.jonasschnelli.ch",
        "seed.btc.petertodd.org",
        "seed.bitcoin.sprovoost.nl"
}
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

Use a TCP socket to connect to peers on the resolved addresses, you being the client and they being the servers.

Bitcoin Core by default only takes 125 peers, 8 of which are outgoing. So, when the program exits, close the socket nicely. Similarly, if you implement concurrent connections, be polite and don't simultaneously connect to too many peers.

### Correctness check

Use a packet sniffer to check that [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#CONNECTION-ESTABLISHMENT) is performed on the remote 8333 port.

You should expect no further communication, as Bitcoin servers waits for clients to greet with `version` first.

### Possible shortcuts

- Ignore incoming connections (as no one would connect to us yet),
- Connect to only one server at one time, so that you don't need concurrency mechanisms.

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

verack is more suitable as the first messgage to implement for its simplicity, as it has no payload and is really just a message header.

Here is a dump of a `verack` message, which is identical from any node.

```
0000   f9 be b4 d9 76 65 72 61 63 6b 00 00 00 00 00 00
0010   00 00 00 00 5d f6 e0 e2
```

`f9 be b4 d9` is the magic number (for mainnet),

`76 65 72 61 63 6b 00 00 00 00 00 00` is command (v-e-r-a-c-k),

`00 00 00 00` is payload length ,

`5d f6 e0 e2` is the checksum of empty string

## Correctness check

Make a verack byte stream. Use your parser to parse it and confirm that it has correct magic, command, payload length, and checksum.

## Reference
https://en.bitcoin.it/wiki/Protocol_documentation#verack

### 3.3 Composing `version` payload

Payload structure of `version` is as follows:

```
  4-byte version – protocol version of us, which in August 2018 is 70015
  8-byte services – bits to signal capability of us
  8-byte timestamp – time of the message
 26-byte addr_recv – recipient of the message, which is a net_addr structre (see below)
 26-byte addr_from – sender, also a net_addr
  8-byte nonce – random number
variable user_agent – similar to browser user-agent strings, a var_str (see below)
  4-byte start_height – of the last block known to us
  1-byte relay – whether they should announce relayed transactions
```

This is dump of an actual `version` message (header+payload):

```
0000   f9 be b4 d9 76 65 72 73 69 6f 6e 00 00 00 00 00
0010   66 00 00 00 c7 2e c7 b4 7f 11 01 00 0d 00 00 00
0020   00 00 00 00 fd 50 65 5b 00 00 00 00 00 00 00 00
0030   00 00 00 00 00 00 00 00 00 00 00 00 00 00 ff ff
0040   78 e6 81 3e fd 36 0d 00 00 00 00 00 00 00 00 00
0050   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0060   d7 df 81 3b ae 3b ec fa 10 2f 53 61 74 6f 73 68
0070   69 3a 30 2e 31 35 2e 31 2f 5d 2a 08 00 01
```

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

## 4. Get more peers

`addr` `getaddr`

## 5. Download blocks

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

#### Bitcoin Core (the official implementation)

### Useful readings

#### Bitcoin 0.0.1 (commit `4405b78d6`)

#### Developer reference
https://bitcoin.org/en/developer-reference