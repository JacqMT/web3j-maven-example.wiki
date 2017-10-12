# Setting up a New Java Project
Creating a Java project that works with Web3j couldn't be easier. Just create a new Java 8 project, with the `org.web3j:core` Maven dependency of the latest version, and you're ready to go!

# Initial Contact - VersionFinder

Create a Java class called VersionFinder, with the required imports and add the below content.
```
public class VersionFinder {

  public static void main (String[] args) throws Exception {
    // Create Web3j client. The below will default to http://localhost:8545
    Web3j web3j = Web3j.build(new HttpService());
    NetVersion netVersion = web3j.netVersion().send();
    Web3ClientVersion clientVersion = web3j.web3ClientVersion().send();

    System.out.println("Client version: " + clientVersion.getWeb3ClientVersion());
    System.out.println("Network version: " + netVersion.getNetVersion());
  }
}
```
Start up a local Ethereum node using [these instructions](Running-an-Ethereum-Node-Locally), then try running the above code. You should see something like this in the console of IntelliJ.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/VersionFinder%20Output.png?raw=true)

Great success!

# Sending Funds
Sending Funds
Begin by writing a new class, `FundsService`.

```
public static void main(String[] args) throws Exception {
   Web3j web3 = Web3j.build(new HttpService());

   String walletId = "4a50789f96b4121a14974d607d6a0f5384ec4af4";
   String walletSource = "~/testnet-keystore/UTC--2017-10-12T11-10-59.66000000Z--" + walletId + ".json";
   Credentials credentials = WalletUtils.loadCredentials(args[0], walletSource);
   String myWalletAddr = "0x" + walletId;

   TransactionReceipt transactionReceipt = Transfer.sendFundsAsync(web3, credentials, myWalletAddr, BigDecimal.valueOf(0.2), Convert.Unit.ETHER).get();

   System.out.println("Funds transfer completed...");
   System.out.println("Hash: " + transactionReceipt.getBlockHash());
   System.out.println("Block number: " + transactionReceipt.getBlockNumber());
}
```
You can now run this program where the first argument to the main method is the password to your wallet file created [here](Generating-a-Wallet-for-Ether-Transactions). Remember to have your [node running locally](Running-an-Ethereum-Node-Locally), as the `HTTPService` will still be pointing to `http://localhost:8545` by default. You should see the below entry appear in your console log for your node.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/Sending%20Funds%20Local%20Node%20Log.png?raw=true)

Once the transfer is complete, you should see something similar to the below in the console log for IntelliJ.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/Sending%20Funds%20Output.png?raw=true)

# Creating Contracts
The next step is to be able to use Solidity to create contract models, transform them into Java classes, and to utilise them in our project. See [Creating Contracts in a Java Project](smart-contracts-in-java) to continue.
