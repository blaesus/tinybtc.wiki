To use the blockchain, we need to have all the blocks. The modern model of initial block download is called *headers-first*. We start synchronization with downloading the block headers (not to be confused with message headers). Only when we obtain the headers of the whole current blockchain, do we start downloading transactions.

First, you have a hard-coded genesis block.

## 5.1 Download headers

### Composing `getheaders`

The first `getheaders` request we would want to send, having only genesis block, is like this:

```
0000   f9 be b4 d9 67 65 74 68 65 61 64 65 72 73 00 00
0010   45 00 00 00 84 f4 95 8d 7f 11 01 00 01 6f e2 8c
0020   0a b6 f1 b3 72 c1 a6 a2 46 ae 63 f7 4f 93 1e 83
0030   65 e1 5a 08 9c 68 d6 19 00 00 00 00 00 00 00 00
0040   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0050   00 00 00 00 00 00 00 00 00 00 00 00 00
```

### Analysing `headers`

If you are doing it right, you should be receiving `headers` response.

### `sendheaders`

Unlike `getheaders`, `sendheaders` is not a request for data. It is an instruction to peers to indicate our preferences for relayed data.

### References

https://en.bitcoin.it/wiki/Bitcoin_Core_0.11_(ch_5):_Initial_Block_Download
https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki

## 5.2 Verifying blocks and transactions

https://en.bitcoin.it/wiki/Protocol_rules
https://bitcoin.stackexchange.com/questions/5838/how-is-difficulty-calculated

### Target

Maximize significant digits.

Some different representations are the same value:
`0x1ab90018` and `0x001ab917`

### The 2015 off-by-one bug
https://www.reddit.com/r/btc/comments/7etyqa/satoshis_bitcoin_difficulty_adjustment_bug/dq7iahc/

## Correction check

The first retarget that changes the target happens between
node
00000000984f962134a7291e3693075ae03e521f0ee33378ec30a334d860034b
and
000000004f2886a170adb7204cb0c7a824217dd24d11a74423d564c4e0904967

### References
https://en.bitcoin.it/wiki/Difficulty
https://en.bitcoin.it/wiki/Target