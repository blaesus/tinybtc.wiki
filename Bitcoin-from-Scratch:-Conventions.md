Conventions

### Integers

This document uses C-style type labels. `uint32` means "unsigned integer of 32 bits" (0 ~ 4294967295), `int8` means "(signed) integer of 8 bits" (-128 ~ 127). Bytes are assumed to be 8 bits.

### Number representation

Unless otherwise specified, literal numbers (like `70015`) are decimal and big-endian (like "normal" numbers). For example, `70015` is seventy-thousand and fifteen.

Numbers prefixed with `0x` are hexadecimal, which are small-endian on byte level and big-endian on bit level. For example, the Bitcoin mainnet magic number would be written as `0xF9BEB4D9`, with `0xF9` as the *least* significant byte. Within `0xF9`, `0xF` is the more significant digit: when converted to decimal, `0xF9` = 15 * 16 + 9 = 249.

Data read from dumps follows the Bitcoin endianness (small except for IP address and port).

### Pronouns
Singular personal pronouns are human; plural are nodes: `I` means the author; `you` means the reader; `we` refers to the software you and I are working on; `they` are other nodes run by other people.

### Terminology

`Node`s and `peer`s are synonyms. There are other programming speaking the Bitcoin protocol. Byte streams are a series of bytes.