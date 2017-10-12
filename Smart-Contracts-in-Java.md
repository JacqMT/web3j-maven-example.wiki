# Creating Contracts
## Smart Contracts with Solidity
### Creating the Contract
Creating the Contract
First, create a new file called "Greeter.sol" in a new directory called _/contracts/solidity_ in your project and save it with the following content:
```
pragma solidity ^0.4.17;
contract mortal {
    address owner;
    function mortal() public { owner = msg.sender; }
    function kill() public { if (msg.sender == owner) selfdestruct(owner); }
}
contract greeter is mortal {
    string greeting;
    // constructor
    function greeter(string _greeting) public {
        greeting = _greeting;
    }
    // getter
    function greet() public constant returns (string) {
        return greeting;
    }
}
```
Next, open a terminal session in this location and run
    solc Greeter.sol --bin --abi --optimize -o ../build

This will trigger Solidity to build the binaries for the contract. The result will be four files - two `.abi` files and two `.bin` files, each for “mortal” and “greeter” as defined above.

### Generating the Java Model
We can use the Web3j CLI tools to generate a Java class for this contract. In your terminal, navigate to your _contracts/build_ directory and run the following command to do this.
    web3j solidity generate ./greeter.bin ./greeter.abi -p org.web3j.example.generated -o ../../src/main/java

### Deploying the Contract
Create a Java class called Greeting, and add the following content
```public static void main(String[] args) throws IOException, CipherException, ExecutionException, InterruptedException {
   String rinkebyKey = args[0];
   String walletFilePassword = args[1];
  
   String rinkebyUrl = "https://rinkeby.infura.io/" + rinkebyKey;
   Web3j web3j = Web3j.build(new HttpService(rinkebyUrl));

   String walletId = "4a50789f96b4121a14974d607d6a0f5384ec4af4";
   String walletSource = "~/testnet-keystore/UTC--2017-10-12T11-10-59.66000000Z--" + walletId + ".json";
   Credentials credentials = WalletUtils.loadCredentials(walletFilePassword, walletSource);

   Greeter contract = Greeter.deploy( web3j, credentials, ManagedTransaction.GAS_PRICE, Contract.GAS_LIMIT, BigInteger.ZERO, new Utf8String("Greetings to the blockchain world!")).get();

   Utf8String greeting = contract.greet().get();
   System.out.println(greeting.getValue());
}
```
We will pass the key and password as arguments at runtime, where the key is the private access token you will have received when [setting up your Infura account](Setting-up-an-Infura-Account) and the password is the one you chose when [creating your wallet](Generating-a-Wallet-for-Ether-Transactions).

Run your program with the correct values for your Infura account and wallet as arguments, and you should see the following in your IntelliJ console.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/Greetings%20Output.png?raw=true)

### Setting Values on the Contracts
The above example only generates a class with constructors and getters on the contract. In order to add a setter, add the following to the "Greeter.sol" file, below the matching getter.
```
// setter
function newGreeting(string _greeting) public {
   greeting = _greeting;
}
```

Rebuild the binaries using Solidity (note that you will need the `--overwrite` flag when you run the command this time) and regenerate the files with the Web3j CLI tools. You’ll now be able to call this method to change the greeting variable on the contract.

Add the following code to the bottom of your main method on the Greeting class.
```
TransactionReceipt transactionReceipt = contract.newGreeting(new Utf8String("Guten Tag, und willkommen!")).get();
System.out.println(transactionReceipt.getTransactionHash());

Utf8String newGreeting = contract.greet().get();
System.out.println(newGreeting.getValue());
```
This will result in an output in the IntelliJ console that shows how the contract has changed.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/Setting%20Contract%20Value%20Output.png?raw=true)

## Viewing the Ether Activity
As mentioned in the [monitoring page](Monitoring-Ether-Transaction-Activity) you can use Rinkeby's EtherScan tool to view the activity of your wallet and the ether transactions that have been completed. Below is what my ether activity for my particular wallet looked like at the end of the session.

![](https://github.com/JacqMT/web3j-maven-example/blob/master/tutorial-images/Rinkeby%20EtherScan%20Overview.png?raw=true)

This offers a lot of high level detail on each of the transactions performed, with the opportunity to drill further down should you wish.