Protocol description
https://en.bitcoin.it/wiki/Protocol_documentation

Bitcoin implementation notes

Networking

DNS bootstrapping

Connect as client
Accept as server

Messaging

Serialization

Documentation is being ambiguous regarding net_addr. It never has a embedded timestamp, in addr. When we talk about it in addr, it's 4byte time + 26byte data. That's it. There are no "two" timestamps.

Notice