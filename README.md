

# create2

Calculate a `CREATE2` address from the command line.

### Installation

The easiest way to install `create2` is via Cargo.

```
$ cargo install create2
```

### Usage

Once installed, the usage is as follows:

```
$ create2 [addr] [salt] [code]
```


举例:

```
https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1014.md

$ create2 0x0000000000000000000000000000000000000000 0x0000000000000000000000000000000000000000000000000000000000000000 0x00

得到 4d1a2e2bb4f88f0250f26ffff098b0b30b26bf38
```
