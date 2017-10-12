# Background
Ether is one of the accepted denominations of Ethereum, and is the fuel for transactions. Ether is always associated with a wallet and address, which can be stored locally in a JSON file, which is the result of the section covering [wallet creation](Generating-a-Wallet-for-Ether-Transactions).

# Obtaining Ether in the 'Real World'
There are only two ways to obtain Ether for real transactions.

1. Buy it
    * Purchase from another user
    * Coinbase
    * BTC Markets

2. Mine it					
    * mainnet => requires dedicated GPUs
    * testnet => quick using your CPU, via a faucet

# Obtaining Ether for Testing
To obtain some Ether for testing, you can request up to 18 a day from the [Rinkeby Faucet](https://faucet.rinkeby.io/). This can also be accessed by visiting the [Rinkeby site](https://www.rinkeby.io/), and selecting Crypto Faucet from the options on the left. This may be a preferred option as the site also offers many other tools for testing with Ether.

Before requesting Ether from the faucet, you will need to have created a public gist in GitHub containing the information of the Ethereum address to credit with the Ether. This is the only information that you need to enter. The content of the gist will need to be “0x” (to explicitly identify it as a hex value) and the address of your wallet. For example, checkout [my gist here](https://gist.github.com/JacqMT/a4fa17725a6bb5f52e8bd30478f8ebbd).

Then, copy the URL to your gist and vist the Rinkeby faucet. Enter your URL, and select the amount of Ether you want to request. You should see the below result.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/Rinkeby%20Faucet.png?raw=true)