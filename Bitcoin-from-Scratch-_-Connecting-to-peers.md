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