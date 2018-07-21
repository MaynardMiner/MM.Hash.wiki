**To Install On Hive:**

**Partition:**

HiveOS partition is not large enough to use MM.Hash. You will have to extend the partition. MM.Hash uses rough around 1gb of space when all miners are downloaded. Download and install a partition manager to modify the partition to extend it. I recommend using `gparted`

**Setup Dependencies**

MM.Hash requires two further Dependencies. The first is 7zip:

`sudo apt-get install p7zip-full`

The second is Powershell.

`curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -`

`sudo curl -o /etc/apt/sources.list.d/microsoft.list https://packages.microsoft.com/config/ubuntu/18.04/prod.list`

`sudo apt-get update`

`sudo apt-get install -y powershell-preview`

**Download Release**

Download latest MM.Hash release, and extract it with either 7zip or unzip to /hive/custom folder.

**Configure Miner**

Open MM.Hash.conf file. Edit arguments as necessary. If you want to just use basic settings- you simply just need to add your wallet address, and you are ready to go! Installing an apt such as gedit can assist with this. MM.Hash full argument list is here:

[Argument List ](https://github.com/MaynardMiner/MM.Hash/blob/master/StartMM.Coin_help.txt)

Once everything is setup, simple reboot PC, and you are mining!

Miner GUI is rough, due to the HIVEOS setup. I was limited in the amount of information I can post, and the space I have to post it. If you want a detailed view of what the miner is doing- Check the "Logs" folder, and open the most recent log. This is a complete background transcript of MM.Hash.
