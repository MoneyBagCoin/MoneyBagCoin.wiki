For security reasons, plese made a backup of your wallet.dat before start


# QT Wallet with GUI

* Synchronized your local wallet.
* Go to _MoneyBag Nodes_ section and select _MoneyBag Nodes_ tab
* Click on _Create..._ button
* In the Alias field, write any name your MoneyBagNode.
* In the Address field, your external IP address : port P2P (default 43210) click OK.
* Click _Copy address_ button and Send to the address 30000 MNB exactly, and wait for 20 confirmations
* Click button “Get Config” and copy the contents.
* Create or Edit a file named MoneyBagCoin.Conf inside this folder
  * Windows: `C:\Users\<YOUR_USER>\Appdata\Roaming\MoneyBagCoin`
  * Mac: `~/Library/Application Support/MoneyBagCoin`
  * Linux: `~/.MoneyBagCoin`
* Replace the rpcuser, rpcpass and port field. 
* Restart the wallet and press button _Start_ your MoneyBagNode


# Linux daemon
* [Install it](https://github.com/MoneyBagCoin/MoneyBagCoin/wiki/Linux-Install) , sync and follow this commands
* `./moneybagcoind masternode genkey` (Copy it)
* `./moneybagcoind getaccountaddress MN` (to create the MasterNode address)
* Transfer 30.000 MNB to the address created on previous step and, and wait for 20 confirmations
* `./moneybagcoind masternode outputs`
* Stop the wallet with `./moneybagcoind stop`
* Edit the config with `nano ~/.MoneyBagCoin/MoneyBagCoin.Conf` and add the your parameters like this example
`rpcuser=user`
`rpcpassword=password`
`staking=0`
`daemon=1`
`gen=0`
`masternode=1`
`masternodeprivkey=YOUR_KEY`
`externalip=YOUR_EXTERNAL_IP`

* Start the wallet with `./moneybagcoind`
* Start the masternode with `./moneybagcoind masternode start`
* Check if you are on the masternode list `./moneybagcoind masternode list pubkey`
