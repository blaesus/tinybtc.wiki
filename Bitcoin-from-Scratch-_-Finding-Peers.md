As Bitcoin is a peer-to-peer protocol, it is easier to start implementation with finding peers, which can be used as standards for future development. Bitcoin is based on **TCP/IP**: we need peers' **IP addresses** and **ports**.

## 1.1 Get list of bootstrapping domains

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