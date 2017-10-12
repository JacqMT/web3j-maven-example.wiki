# Running an Ethereum Node Locally
Then, run the following command in your console

    geth --rpcapi personal,db,eth,net,web3 --rpc --rinkeby console

This will spin up an Ethereum node locally, displaying the output in the terminal. The console value is then added in order to activate the Geth console so that you can check on the status of your node sync. This is done use the `eth.syncing` command, which will either return “false”, or the current status of the sync.

The sync status can be checked at any point by entering the `eth.syncing` command and pressing enter, as the console is always active amongst the logging.

To stop a local node, type `exit` and press enter. This will immediately terminate the node.