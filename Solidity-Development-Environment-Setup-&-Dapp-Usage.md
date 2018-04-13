Welcome to the WurkNow wiki!

**Solidity Development Environment Setup**

Needed Packages(MacOsx)
Open Terminal. Connect to Internet. Run these commands. 

•	**HomeBrew**

Install Package Manager “HomeBrew” for Mac Os if you haven’t installed already.
xcode-select --install
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew doctor
brew install caskroom/cask/brew-cask

If you already have Brew, Please run
brew update 
brew upgrade


•	**Nodejs**
Npm – brew install npm

•	**Metamask**
Install Metamask chrome extension and set up Rinkeby test net

•**Mist**
Download it from https://github.com/ethereum/mist/releases
Setup Rinkeby testnet
Get test ether from Rinkeby faucet

•	**Remix**
Launch  inbuilt browser IDE using remix.ethereum.org

•	**Geth**
brew tap ethereum/ethereum 
brew install ethereum


•	**Truffle IDE:**
npm install –g truffle
truffle init

•	**Ganache – Personal in-memory Blockchain Client for Dapp Dev**
Download http://truffleframework.com/ganache

•	**Blockchain  testnet Explorer**
https://rinkeby.etherscan.io

 
•	For transferring data from external source, use **Oraclize** APIs (via URL) or write your own W3Js logic to push the data in Eth store.

**Notes Regarding WurkNow/TimeTrack Dapp:**

_This DApp is only for educational purposes and may have some bugs or uncovered important situations for production uses.__

GitHub Link: [https://github.com/codebama1/WurkNow](https://github.com/codebama1/WurkNow)


**Usage:**

* Start testrpc by invoking Ganache – in memory private development blockchain.
* Clone or download this repo to a folder.
* Open a command prompt on the repo's main directory.
* Execute __npm install__ to install libraries.
* Install Metamask chrome extension and import existing DEN from Ganache. This should be done every time Ganache restarts.
* In Metamask, setup the private network in Custom RPC pointing to node where Ganache is running
* Execute __truffle migrate__ or __truffle.cmd migrate__ on Windows.
* Execute __npm run dev__ to start a lite-server and it will open DApp in a browser tab
* Each employee has his own address in this contract. So Metamask should be appropriately account changed, before accessing any of the services like "Add Employee", "Punch In" or "Punch Out" in corresponding employees panel.
* If Employee goes out of office in half an hour, his break violation count goes up i.e if Punch Out - Punch In time is less than 1800 seconds, break violation count goes up and is obtained from Ethereum DB.
* Right now there are only 3 employees and this Dapp is MVP for Proof of concept.
* To execute transactions, Gas limit and gas price I usually set in metamask is 2100000 and 5 gwei i.e around 0.01 ether. 



