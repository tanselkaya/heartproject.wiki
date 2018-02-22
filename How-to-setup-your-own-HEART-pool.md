Solo nodes and miners add stability to the HEART network and help to decentralize it. It is not possible to bring down a network composed of many nodes and miners that are interconnected and are located on different parts of the world. 

As the number of miners increase, the total network hashrate grows and the difficulty of finding a solution to the mining problem also increases. This might make it highly improbable for some low hash miners to find solutions and get rewards. Then it is time to unite hash powers and join a pool. 

Creating your own HEART pool is easy. Whether you want to do it as a group of friends or for a particular cause, you can always setup a pool and bring different devices with different powers together. 

Cryptonote Universal Pool is a great open source project that you can use for this purpose. Here we are detailing the process for Ubuntu 16.04. There are three components. The daemon and wallet provide the infrastructure, there is a pool software that runs on node.js and finally there are web pages that are browsed.

1. First you have to arrange a server for the pool. You can use your own machine or rent a server from a hosting provider. We have provided howto's for two service providers. You can refer to them in this Wiki.
2. Compile the source code for the HEART daemon and the wallet. Again you can find a detailed guide in the Wiki.
3. Run the HEART daemon on some designated port on the server and make the wallet connect to it. Here pool-wallet.bin refers to a wallet that has been created for the pool. It will be used to store the rewards the pool earns and it will make the payments to it's contributors.

* heartd --rpc-bind-ip 127.0.0.1 --rpc-bind-port 9998
* walletd -w pool.bin.wallet -p Luna78 —daemon-address=127.0.0.1 —daemon-port=9998 —bind-address 127.0.0.1 —bind-port 9999

4. Get the dependencies for the pool. The pool requires node.js and its packet manager np

* apt-get install git redis-server libboost-all-dev nodejs-dev nodejs-legacy npm cmake libssl-dev
* service redis-server start
* git clone https://github.com/moneromooo/cryptonote-universal-pool heartpool
* cd heartpool
* npm rebuild

The most problematic part may be getting node.js to properly on your server. 

You can install nvm to make your life easier.

* apt-get install curl
* curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
* command -v nvm (restart your console)
* nvm install 0.10.25
* nvm use 0.10.25
* npm install bignum
* node init.js
* Later if you get "Block Unlocker Died" errors, change the package.json file. Make aysnc 1.5.2, redis 0.12.1. Remove the folder node_modules and call again npm update

5. Once you have node.js succesfully installed on your server. It is time to configure the pool. Edit the config.json file inside your heartpool folder.

You have to indicate the pool wallet address, the api port and the daemon port as a minimum.

{
    "coin": "HEART",
    "symbol": "HRT",
    "coinUnits": 100000000,
    "coinDifficultyTarget": 60,

    "logging": {
        "files": {
            "level": "info",
            "directory": "logs",
            "flushInterval": 5
        },
        "console": {
            "level": "info",
            "colors": true
        }
    },

    "poolServer": {
        "enabled": true,
        "clusterForks": "auto",
        "poolAddress": "heTaJnEhLzUabay5UygB1k4vGxX3F4FfVLJcucAfxYZ9LqFTozBZHbuFRu5UVnfKw6U229AXBnguJ74A5VHk14Lg1r8g8SgMU",
        "blockRefreshInterval": 1000,
        "minerTimeout": 900,
        "ports": [
            {
                "port": 3333,
                "difficulty": 100,
                "desc": "Low end hardware"
            },
            {
                "port": 5555,
                "difficulty": 2000,
                "desc": "Mid range hardware"
            },
            {
                "port": 7777,
                "difficulty": 10000,
                "desc": "High end hardware"
            },
            {
                "port": 8888,
                "difficulty": 10000,
                "desc": "Hidden port",
                "hidden": true
            }
        ],
        "varDiff": {
            "minDiff": 100,
            "maxDiff": 200000,
            "targetTime": 100,
            "retargetTime": 30,
            "variancePercent": 30,
            "maxJump": 100
        },
        "fixedDiff": {
            "enabled": true,
            "addressSeparator": "."
        },
        "shareTrust": {
            "enabled": true,
            "min": 10,
            "stepDown": 3,
            "threshold": 10,
            "penalty": 30
        },
        "banning": {
            "enabled": true,
            "time": 600,
            "invalidPercent": 25,
            "checkThreshold": 30
        }
    },

    "payments": {
        "enabled": true,
        "interval": 600,
        "maxAddresses": 50,
        "mixin": 3,
        "transferFee": 100000,
        "minPayment": 500000000,
        "maxTransactionAmount": 0,
        "denomination": 1000000000
    },

    "blockUnlocker": {
        "enabled": true,
        "interval": 30,
        "depth": 10,
        "poolFee": 2,
        "devDonation": 0.1,
        "coreDevDonation": 0.1,
        "extraFeaturesDevDonation":0.1
    },

    "api": {
        "enabled": true,
        "hashrateWindow": 600,
        "updateInterval": 5,
        "port": 8117,
        "blocks": 30,
        "payments": 30,
        "password": "your_password"
    },

    "daemon": {
        "host": "127.0.0.1",
        "port": 9998
    },

    "wallet": {
        "host": "127.0.0.1",
        "port": 19454
    },

    "redis": {
        "host": "127.0.0.1",
        "port": 6379
    },

    "monitoring": {
        "daemon": {
            "checkInterval": 60,
            "rpcMethod": "getblockcount"
        },
        "wallet": {
            "checkInterval": 60,
            "rpcMethod": "getbalance"
        }
    },

    "charts": {
        "pool": {
            "hashrate": {
                "enabled": true,
                "updateInterval": 60,
                "stepInterval": 1800,
                "maximumPeriod": 86400
            },
            "workers": {
                "enabled": true,
                "updateInterval": 60,
                "stepInterval": 1800,
                "maximumPeriod": 86400
            },
            "difficulty": {
                "enabled": true,
                "updateInterval": 1800,
                "stepInterval": 10800,
                "maximumPeriod": 604800
            },
            "price": {
                "enabled": true,
                "updateInterval": 1800,
                "stepInterval": 10800,
                "maximumPeriod": 604800
            },
            "profit": {
                "enabled": true,
                "updateInterval": 1800,
                "stepInterval": 10800,
                "maximumPeriod": 604800
            }
        },
        "user": {
            "hashrate": {
                "enabled": true,
                "updateInterval": 180,
                "stepInterval": 1800,
                "maximumPeriod": 86400
            },
            "payments": {
                "enabled": true
            }
        }
    }
}

6. It might be a good idea to have a domain name for your pool. The default pool for HEART is pool.heartproject.io. Once you have web server available, just upload the contents of the website-example folder. 
7. There is another configuration file you have to complete to connect the website to the pool software. It is the config.js file. Here you have to point to the pool server and give your domain name. The default pool runs on port 8117 (the api port), the pool server is called heartpool.heartproject.io and the web server for this pool runs on pool.heartproject.io.

var api = "http://heartpool.heartproject.io:8117";

var poolHost = "pool.heartproject.io";

var irc = "irc.freenode.net/#heartpool";

var email = "support@heartproject.io";

var cryptonatorWidget = ["{symbol}-BTC", "{symbol}-USD", "{symbol}-EUR"];

var easyminerDownload = "https://github.com/zone117x/cryptonote-easy-miner/releases/";

var blockchainExplorer = "http://chainradar.com/{symbol}/block/{id}";

var transactionExplorer = "http://chainradar.com/{symbol}/transaction/{id}";

var themeCss = "themes/default-theme.css";

8. Once yu have everything set up, you should be able to connect to your pool website and monitor your pools activity.