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


Networking

DNS bootstrapping

Connect as client
Accept as server

Messaging

Serialization

Notice

## Things you can get away with

No ipV6. (Majority of nodes are uses ipv4).