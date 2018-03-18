This is a short guide to show you how you can compile HEART source code on Ubuntu 16.04.3 LTS. 

1. First obtain an Ubuntu image from https://www.ubuntu.com/download/desktop 
2. You can either install Ubuntu on your computer or use a live USB stick.
2a. If you choose to install Ubuntu on your machine and would like to function as a node, make sure you have about 10 GB free space for keeping the blockchain. The recommended amount of RAM is 2GB.
2b. You can always keep Ubuntu on a small USB stick and use it as your miner and wallet. Download the Rufus tool from https://rufus.akeo.ie/ Use the tool to format the USB stick and make it bootable. Use the Ubuntu image to create the live USB stick.
3. Once you have Ubuntu running, make updates by calling "apt-get update" from a terminal screen. If you have trouble with the update, you can change the "Softwares & Updates" setting and choose an alternative site.
4. Install the necessary libraries by calling "sudo apt-get install build-essential git cmake libboost-all-dev" 
5. Get the code from the HEART Project repository "git clone https://github.com/tanselkaya/heartproject"
6. Go into the repository "cd heartproject" and call "make" to build the wallet, HEART daemon and the miner. You can find the binaries under the build/release/src folder.  

You can always use screen to run the daemon in the background. Call screen -r to attach a detached screen and get a list of screens. Use screen -x to attach to an already attached screen and use screen -S to create a screen with a nickname. You can use the :sessionname directive to name a screen and use Ctrl A + D to detach it.
 