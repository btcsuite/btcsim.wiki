Running the default simulation
==============================

Launch btcsim:

    btcsim

Known issue - if you see:

    Error reading tx curve CSV: open tx-curve-linear.csv: no such file or directory

please workaround by running btcsim from the project directory:

    cd $GOPATH/src/github.com/conformal/btcsim

    btcsim

You should see some information from btcwallet connecting the the chain server, generating addresses, then the miner mining blocks:

    2014/09/23 17:40:41 Starting btcd on simnet...
    17:40:42 2014-09-23 [INF] BTCW: RPCS: RPC server listening on 0.0.0.0:18557
    17:40:42 2014-09-23 [INF] BTCW: RPCS: RPC server listening on [::]:18557
    17:40:42 2014-09-23 [INF] CHNS: Established websocket RPC connection to btcd
    17:40:42 2014-09-23 [INF] BTCW: New websocket client 127.0.0.1:59483
    17:40:43 2014-09-23 [INF] BTCW: Started rescan from block xxx (height 0) for 1 address
    2014/09/23 17:40:43 localhost:18557: Creating wallet addresses. This may take a while...
    17:40:43 2014-09-23 [INF] BTCW: Finished rescan for 1 address (synced to block xxx, height 0)
    2014/09/23 17:40:49 Generating 20000 blocks ...

Since the simnet blockchain starts out with zero difficulty, it doesn't give enough time between the blocks to control mining. We want to simulate the blockchain structure as per the input, so we need to have a fine grained control over the mining such that only one block is generated when toggling the miner.

Once the required number of blocks are generated, the mining is stopped and the required number of utxos and transactions are generated:

    2014/09/23 18:44:21 19999: block# xxx: no of utxos: 19896, no of transactions: 1
    2014/09/23 18:44:21 === row: 19999 === next block utxos: 2000 === transactions: 0
    +
    2014/09/23 18:44:31 20000: block# xxx: no of utxos: 19897, no of transactions: 1
    2014/09/23 18:44:31 === row: 20000 === next block utxos: 4000 === transactions: 1000
    2014/09/23 18:44:31 Generating 1000 transactions ...
    +
    2014/09/23 18:45:35 20001: block# xxx: no of utxos: 19899, no of transactions: 1001
    2014/09/23 18:45:35 === row: 20001 === next block utxos: 6000 === transactions: 2000
    2014/09/23 18:45:35 Generating 2000 transactions ...

After all the rows of the input CSV are processed, the simulations stops automatically and the stats will be displayed:

    18:40:37 2014-09-23 [INF] BTCW: Shutdown complete
    2014/09/23 18:40:37 Miner shutdown successfully
    2014/09/23 18:40:37 Actor on localhost:18557 shutdown successfully
    2014/09/23 18:34:04 Average transactions per sec: 22.59
    2014/09/23 18:34:04 Maximum transactions per block: 2001