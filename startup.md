## Start bitcoind

[bitcoin.conf](https://github.com/hirokuma/arkd/wiki/scripts#bitcoinconf)

```bash
bitcoind -daemon
```

## Start electrs

[Blockstream/electrs](https://github.com/Blockstream/electrs).  
Build and copy binary file to your path.

[start-electrs.sh](https://github.com/hirokuma/arkd/wiki/scripts#start-electrssh)

```bash
./start-electrs.sh
```

## Create wallet

```bash
$ bitcoin-cli createwallet ""
```

## Generate blocks to get balance

[generate.sh](https://github.com/hirokuma/arkd/wiki/scripts#generatesh)

```bash
$ ./generate.sh 101
```

## Start arkd-wallet

[start-wallet.sh](https://github.com/hirokuma/arkd/wiki/scripts#start-walletsh)

```bash
$ ./start-wallet.sh
```

## Start arkd

* `ARKD_VTXO_TREE_EXPIRY < 512`: VTXO expiry unit = block
* `ARKD_VTXO_TREE_EXPIRY >= 512`: VTXO expiry unit = blocktime

[arkd.sh](https://github.com/hirokuma/arkd/wiki/scripts#arkdsh)

```bash
$ ./arkd.sh
```

## Initialize arkd

```bash
$ ./arkd.sh init
```

## Fund to arkd

```bash
$ ./arkd.sh wallet address
$ bitcoin-cli sendtoaddress <address> <BTCamount>
$ ./generate.sh 2
```

## Initialize client 1

* [1.sh](https://github.com/hirokuma/arkd/wiki/scripts#1sh)
* [cli.sh](https://github.com/hirokuma/arkd/wiki/scripts#clish)

```bash
$ ./1.sh init
```

## Boarding

```bash
$ ./1.sh receive
$ bitcoin-cli sendtoaddress <boarding_address> <BTCamount>
$ ./generate.sh
$ ./1.sh settle
$ ./generate.sh
```