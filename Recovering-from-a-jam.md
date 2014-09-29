Recovering from a jam
=====================

In case `btcsim` is not responding, a clean shutdown can be forced by sending a `Ctrl+C` interrupt. This will interrupt any ongoing transactions, mining etc and pass the interrupt to the `btcd` and `btcwallet` background instances. `btcd` can take a while to shutdown, especially if it's in the process of mining a large block, so keep an eye on `miner.log`. Usually this should be sufficient for a clean recovery.

If it takes more than a couple of minutes after `Ctrl+C` and `btcsim` is still not responding, you'll need to follow these steps:

* send a kill signal to btcsim: kill \`pidof btcsim\`
* find pids of `btcd`, `btcwallet`: `ps aux | grep "--datadir=/tmp/"`
* send a kill signal to the above pids (generally 1 chain server, 1 miner, 1 actor)
* if required, remove the datadir, logdir from the earlier `ps` output. (generally this is in `/tmp` so it shouldn't be a problem to let them be)