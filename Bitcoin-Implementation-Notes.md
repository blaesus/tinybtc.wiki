## 1. Addressing

Node discover details (ADDRessing etc.)
https://en.bitcoin.it/wiki/Satoshi_Client_Node_Discover

Documentation is being ambiguous regarding net_addr. It never has a embedded timestamp, in addr. When we talk about it in addr, it's 4byte time + 26byte data. That's it. There are no "two" timestamps.

If more than 1000 cached, don't `getaddr`.

Clear AddrRecord older than 14 days.

## 2. Finding peers

Protocol description
https://en.bitcoin.it/wiki/Protocol_documentation


Additional networking documentaion
https://en.bitcoin.it/wiki/Network

## 3. Block

### Block header

Two description of the header concept exist:
https://en.bitcoin.it/wiki/Protocol_documentation#Block_Headers
https://en.bitcoin.it/wiki/Block_hashing_algorithm

One says it has a permanent zero txn_count, one says none. The version without the `txn_count` seems to be correct.

Networking

DNS bootstrapping

Connect as client
Accept as server

Messaging

Serialization

Notice

## Things you can get away with

No ipV6. (Majority of nodes are uses ipv4).