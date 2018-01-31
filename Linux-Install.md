# Build linux daemon

**If you are looking for prebuilt daemon, you can download it from [here](https://github.com/MoneyBagCoin/MoneyBagCoin/releases/latest)**


Tested on Ubuntu 16.04 but it will works on other debian based SO

`sudo apt-get update`

`sudo apt-get install git build-essential libboost1.58-all-dev libssl-dev libdb4.8++-dev libminiupnpc-dev `

`git clone https://github.com/MoneyBagCoin/MoneyBagCoin`

`cd MoneyBagCoin/src/`

`make -f makefile.unix`

now run it with `./moneybagcoind`

to edit the config run `nano ~/.MoneyBagCoin/MoneyBagCoin.conf`