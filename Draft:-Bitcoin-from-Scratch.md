## 1. Finding Peers

Bitcoin is a p2p software. The first thing we need to do is finding *peers*.
Peer nodes can send you a list of peers, but to get that, we first need to connect find these peers.
The current method to bootstrap peer list is to resolve a few hard-coded domains. The A records returned are a list of Bitcoin nodes.

Bitcoin is based on TCP/IP protocol which means you'll need the **IP address** and **port** for Bitcoin communication.

The protocol is documented in:
https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#DNS_Addresses

### 1.1 Save list of bootstrap domains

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
}
```

### 1.2 Name resolution

Just resolve them and the `A` records refers to the Bitcoin nodes.

If you don't want to do this programmatically, you can also manually resolve them and keep the IP list. In total the seven domains yields more than 100 IPs, which are quite sufficient for prototype development.

DNS resolution cannot tell you the port. However, basically everyone uses `8333` for mainnet and `18333` for testnet. You most likely want to use `8333`.

### 1.3 Save the list

### Correctness check

Connect to the resolved IPs manual on 8333. If it connects then you're probably doing it right. Not all IPs addresses are constantly online, though. Try a few to make sure.

### Possible omissions

- Skip IPv6 peers. (The majority of nodes are on still IPv4.)

## 2. Connecting with peers

Use a TCP socket to connect to the bootstrapped addresses and ports, you being the client and they being the servers.

When the program exits, close the socket nicely. Bitcoin servers by default only keeps 128 clients.

### Correctness check

Use a packet sniffer to check that ACK is sent back. Bitcoin servers do not initiate communication: clients need to initiate version handshake (see below). Therefore, after successful connection, you should expect no further communication.

### Possible omissions

- Ignore incoming connections (as no one would connect to you yet)

## 3. Version handshake

## 4. Get more peers

This


## 5. Download blocks

### 5.1 Building genesis

## 6. Verify blocks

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

### Useful tools

WiredShark

Bitcoin Core (the official implementation)

### Useful readings

