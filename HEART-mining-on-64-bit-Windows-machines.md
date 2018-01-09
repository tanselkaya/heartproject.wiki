Mining HEART on Windows machines is very easy. Just download the Claymore miner from our official pool page and enter your wallet address. You are ready to mine. Unfortunately we don't offer a 32 bit mining software currently. We'll be adding this support soon.

1. Visit pool.heartproject.io and visit the Getting Started page. 
Download the Claymore CPU miner from http://pool.heartproject.io/Claymore_HEART_CPU_Miner_v3_9.zip

2. Edit the config file 
* -o stratum+tcp://heartpool.heartproject.io:3333 
* -u heTNsj7rAb2cHVU4Ph9PLvWxG18z3uhcTXdTdsATmAcge7yRonyddDt7ZreJLY8VysDas6D2xLt8icNm2941Jh982zsFfHnbe
* -t 1
* -p x
* Here you should enter your own wallet address after the -u directive. You can enter the number of threads after the -t directive. If you have a 4 core CPU, running the miner at 4 threads will maximize the mining power.

3. The Claymore miner uses some of your hashes for the developer. You can prevent this by calling the application with the -nofee command. This will prevent the developer from getting any shares at the expense of slowing down your miner.    