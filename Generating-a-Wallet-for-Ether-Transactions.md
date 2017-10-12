The first step is to install the web3j CLI tools. On OSX you can do this by using the command `brew tap web3j/web3j && brew install web3j`. Otherwise, the tools are available [here](https://github.com/web3j/web3j/releases/) as a downloadable ZIP.

Now it is easy to create a wallet to store your Ether. Simply run `web3j wallet create` in your terminal and follow the instructions.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/Generate%20a%20Wallet.png?raw=true)

The file created contains several fields that describe the wallet, with the key ones being **address**, **cipher**, and **ciphertext**. The address is the information you need to use to create a gist on GitHub for use by an Ether Faucet, as described in the [Introduction to Ether](ethereum-and-ether) page.