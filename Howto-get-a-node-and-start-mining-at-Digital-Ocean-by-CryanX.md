Digital Ocean is one of the best cloud providers in terms of community support, especially for web projects. It may not be the best option for mining but if you want to start mining fast and doesn't want to spend time on configurations etc. Digital Ocean can be a good option among many others (AWS, GC, local cloud provider, an old connected home laptop, etc.)

* Go to [Digital Ocean](https://www.digitalocean.com)
* Open an account (if you don't have one)
* Sign in
* Select CREATE>Droplets
* Select Ubuntu 16.04.3 from 'Choose an image' section
* Pick your size; it's recommended to have min 2GB ram, but you can 'increase your size' later 'without loosing your server' if you need to
* Choose a datacenter region. Any region is no different, but it's recommended to select the 'closest'. Sub numbers like 2 or 3 (below the region name) is not important, unless you need more servers.
* You can pass the additional options and move to SSH. Creating an SSH key (to use with all your server repo in digital Ocean) is recommended. By this way you will be able to protect your server. More details about SSH keys are [here](https://www.digitalocean.com/community/tutorials/how-to-use-ssh-keys-with-digitalocean-droplets)
* Once you select your SSH key, choose a name (no space allowed) and press create.
* It will take a minute or more to have your server up and running and you will see your server available in your droplets list
* When it's alive, copy yourSERVERIP#, open a terminal, and write ssh root@yourSERVERIP# (this is your XXX.XXX.XXX ip number just to make you sure)
* When you connect; first thing first change your root password. To do this, go to your Digital Ocean droplets list, select your server (click on it), select access from the left menu, click 'reset root password'. It will send you a new password, which you will be able to reset it from terminal window by writing "passwd ubuntuuser"
* It's recommended to add a new sudo user (don't do use your root for everything - Sudo user: Super user with privileges)
* To do that execute: adduser username (username here is whatever you want), fill the password, done.
* Then give this user sudo by executing: usermod -aG sudo username
* That's all! Now you can can start implementing Heart according to the guideline [here](https://github.com/tanselkaya/heartproject/wiki/Compiling-HEART-on-Ubuntu:-The-miner,-the-node-and-the-wallet)
* And follow this guide to start mining [here](https://github.com/tanselkaya/heartproject/wiki/First-Steps-to-Mining-on-Ubuntu-16.04)

[Digital Ocean](https://www.digitalocean.com): Cloud computing designed for developers<BR>
DigitalOcean is a simple and robust cloud computing platform, designed for developers