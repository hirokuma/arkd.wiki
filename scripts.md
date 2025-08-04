## arkd/ark-cli scripts

### start-wallet.sh

```bash
#!/bin/bash

ARKW=../build/arkd-wallet-linux-amd64

export ARKD_WALLET_BITCOIND_RPC_USER=testuser
export ARKD_WALLET_BITCOIND_RPC_PASS=testpass
export ARKD_WALLET_BITCOIND_RPC_HOST=localhost:18443
export ARKD_WALLET_BITCOIND_ZMQ_BLOCK=tcp://localhost:28332
export ARKD_WALLET_BITCOIND_ZMQ_TX=tcp://localhost:28333
#export ARKD_WALLET_NEUTRINO_PEER=localhost:18444

# https://github.com/arkade-os/arkd/blob/master/docker-compose.regtest.yml
export ARKD_WALLET_ESPLORA_URL=http://localhost:3002
export ARKD_WALLET_DATADIR=./data/regtest
export ARKD_WALLET_NETWORK=regtest
export ARKD_WALLET_LOG_LEVEL=6
export ARKD_WALLET_PORT=6060

$ARKW
```

### arkd.sh

```bash
#!/bin/bash

export ARKD=../build/arkd-linux-amd64
export PASSWD=aaaaaaaa

export ARKD_PORT=7170
export ARKD_LOG_LEVEL=6
export ARKD_NO_MACAROONS=true
export ARKD_VTXO_TREE_EXPIRY=512
if [ $ARKD_VTXO_TREE_EXPIRY -ge 512 ]; then
        export ARKD_SCHEDULER_TYPE=gocron
else
        export ARKD_SCHEDULER_TYPE=block
fi
export ARKD_ROUND_INTERVAL=30
export ARKD_UNILATERAL_EXIT_DELAY=512
export ARKD_BOARDING_EXIT_DELAY=1024
export ARKD_DATADIR=./data/regtest
export ARKD_WALLET_ADDR=localhost:6060
export ARKD_ESPLORA_URL=http://localhost:3002
export ARKD_VTXO_MIN_AMOUNT=1
export ARKD_LIVE_STORE_TYPE=inmemory
export ARKD_EVENT_DB_TYPE=badger
export ARKD_DB_TYPE=sqlite
export ARKD_UNLOCKER_TYPE="env"
export ARKD_UNLOCKER_PASSWORD="$PASSWD"
export ARKD_ALLOW_ZERO_FEES="true"

ARKD_URL=http://localhost:$ARKD_PORT

if [ "$1" == "init" ]; then
        $ARKD --url=$ARKD_URL wallet create --password $PASSWD
        $ARKD --url=$ARKD_URL wallet unlock --password $PASSWD
elif [ "$1" == "unlock" ]; then
        $ARKD --url=$ARKD_URL wallet unlock --password $PASSWD
else
        $ARKD --url=$ARKD_URL $@
fi
```

### cli.sh

```bash
#!/bin/bash

ARK=../pkg/ark-cli/build/ark-linux-amd64
CLI="$ARK --network=regtest --datadir=$ARK_WALLET_DATADIR"

if [ "$1" == "init" ]; then
        $CLI init --password $PASSWD --server-url localhost:7170 --explorer http://localhost:3002
elif [ "$1" == "pay" ]; then
        $CLI send --to $2 --amount $3 --password $PASSWD
elif [ "$1" == "settle" ] || [ "$1" == "recover" ]; then
        $CLI $1 --password $PASSWD
else
        $CLI $@
fi
```

### 1.sh

```bash
#!/bin/bash

export ARK_WALLET_DATADIR=./data/regtest/cli1
export PASSWD=bbbbbbbb

./cli.sh $@
```

## others

### bitcoin.conf

```conf
server=1
txindex=1
regtest=1

zmqpubrawblock=tcp://127.0.0.1:28332
zmqpubrawtx=tcp://127.0.0.1:28333

[regtest]
#rpcuser=testuser
#rpcpassword=testpass
rpcauth=testuser:90d538109436dcea4d3da67f65d6aa00$21214960fe9d1bbd9d5f40ab16212fe9aa3d87a59e2cfef91232729c5de00657
fallbackfee=0.000001

# SPV
blockfilterindex=1
peerblockfilters=1
```

### start-electrs.sh

```bash
#!/bin/bash

cnt=0
while :
do
        dl=`bitcoin-cli getblockchaininfo | jq .initialblockdownload`
        if [ "$dl" == "false" ]; then
                if [ $cnt -ne 0 ]; then
                        sleep 10
                fi
                break
        fi
        cnt=$((cnt+1))
        sleep 3
done

ELECTRS=electrs

DATADIR="$HOME/.bitcoin/regtest/electrs"
NETWORK="regtest"
RPCUSER="testuser"
RPCPASS="testpass"
ZMQ_ADDR="localhost:28332"
ELECTRUM_URL="localhost:50001"
REST_URL="0.0.0.0:3002"
ESPLORA_URL="*"

$ELECTRS --db-dir="$DATADIR" \
    --network="$NETWORK" \
    --cookie="${RPCUSER}:${RPCPASS}"  \
    --zmq-addr="$ZMQ_ADDR" \
    --electrum-rpc-addr="$ELECTRUM_URL" \
    --http-addr="$REST_URL" \
    --cors="$ESPLORA_URL"
```

### generate.sh

For `bitcoind` regtest block generation.

```bash
#!/bin/bash

PERIOD=60
NUM=$1
if [ "$NUM" == "" ]; then
        NUM=1
elif [ "$NUM" == "auto" ]; then
        while :
        do
                date
                bitcoin-cli generatetoaddress 1 `bitcoin-cli getnewaddress`
                sleep $PERIOD
        done
fi
bitcoin-cli generatetoaddress $NUM `bitcoin-cli getnewaddress`
```
