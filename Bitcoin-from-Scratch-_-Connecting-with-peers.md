Use a TCP socket to connect to peers on the resolved addresses, you being the client and they being the servers.

Bitcoin Core by default only takes 125 peers, 8 of which are outgoing. So, when the program exits, close the socket nicely. Similarly, if you implement concurrent connections, be polite and don't simultaneously connect to too many peers.

### Correctness check

Use a packet sniffer to check that [TCP handshake](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#CONNECTION-ESTABLISHMENT) is performed on the remote 8333 port.

You should expect no further communication, as Bitcoin servers waits for clients to greet with `version` first.

### Possible shortcuts

- Ignore incoming connections (as no one would connect to us yet),
- Connect to only one server at one time, so that you don't need concurrency mechanisms.