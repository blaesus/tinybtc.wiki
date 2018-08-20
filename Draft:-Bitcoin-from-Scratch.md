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