Recovering from a jam
=====================

In case `btcsim` is not responding, a clean shutdown can be forced by sending a `Ctrl+C` interrupt. This will interrupt any ongoing transactions, mining etc and pass the interrupt to the `btcd` and `btcwallet` background instances. `btcd` can take a while to shutdown, especially if it's in the process of mining a large block, so keep an eye on `miner.log`. Usually this should be sufficient for a clean recovery.

If it takes more than a couple of minutes after `Ctrl+C` and `btcsim` is still not responding, as a last resort, you can try these steps:

* Optional - report an [issue on btcsim](https://github.com/conformal/btcsim/issues) including the full goroutine stack dump from [the profiler] (http://localhost:6060/debug/pprof/goroutine?debug=2). Additional debug information maybe required based on the contents of the goroutine stack dump
* Find and kill the main `btcsim` process
* Find and kill the background `btcd`, `btcwallet` launched by `btcsim`. pids of the launched processes are written to `node.pid` `miner.pid` `actor-*.pid` of the app data directory.
* If required, remove the `datadir`, `logdir` used by the above processes

Note: 

* btcsim uses `btcutil.AppDataDir` for writing logs, pids etc:

POSIX (Linux/BSD): ~/.btcsim  
Mac OS: $HOME/Library/Application Support/Btcsim  
Windows: %LOCALAPPDATA%\Btcsim  
Plan 9: $home/btcsim  

* btcsim uses `ioutil.TempDir` for getting a temp working directory, so you can find `btcd` and `btcwallet` instances by observing the `datadir` and `logdir` arguments in the processes