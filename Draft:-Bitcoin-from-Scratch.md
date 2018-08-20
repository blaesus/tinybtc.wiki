## 1. Finding Peers

Bitcoin is a p2p software. The first thing we need to do is finding *peers*.
Peer nodes can send you a list of peers, but to get that, we first need to connect find these peers.
The current method to bootstrap peer list is to resolve a few hard-coded domains. The A records returned are a list of Bitcoin nodes.

The protocol is documented in:
https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discovery#DNS_Addresses

### 1.1 Hard-code a list of bootstrap domains

A list of bootstrap domain names can be found in Bitcoin core's [chainparams.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/chainparams.cpp). (Search for `vSeeds.emplace_back`)

As of 20 August 2018, the list:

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

### 1.2 DNS them

### 1.3 Save the list

### Omissions you can get away with
- No IPV6

## 2. Connecting with peers

## 3. Version handshake

## 4. Get more peers

This


## 5. Download blocks

### 5.1 Building genesis

## 6. Verify blocks

## 7. Sending transactions

## 8. Mining