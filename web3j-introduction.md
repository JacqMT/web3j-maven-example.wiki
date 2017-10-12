# Introduction
Web3j is a Java library that sits between Ethereum and Java applications. It is available as a SpringBoot starter if you want to wire your project using the Spring framework, and it is also available as a Maven plugin.

# Download Artifacts
* Available for Java 8 (`org.web3j:core`) and Android (`org.web3j:core-android`)
* CLI tools downloadable [here](https://github.com/web3j/web3j/releases/) as downloadable ZIP
    * Or with Homebrew: `brew tap web3j/web3j && brew install web3j`

# Features
* Uses JSON-RPC to communicate with Ethereum nodes via their clients
* Sync/async & RX Observable API
* Ethereum wallet support
* Smart contract wrappers
* CLI tools
* Android compatible

# Integration Challenges
* Ethereum works with 256 bit native numeric types
* Wallet management
* Multiple transaction types
* Smart contract application binary interface encoders/decoders
