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