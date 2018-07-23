**Miner Arguments**

Miner arguments are added to either StartMM.Coin(UNIX), StartMM.Coin.bat(Windows), or MM.Hash.conf(HiveOS).

You must first specify launching the program for UNIX and Windows versions:

UNIX:

`#!/bin/bash

pwsh -command "&.\MM.Coin.ps1`

Windows:

`powershell -version 5.0 -noexit -executionpolicy bypass -windowstyle maximized -command "&.\MM.CoinW.ps1`

HIVE

No launch necessary. HiveOS launched program for you.

The next step is adding your arguments. A full list of arguments is here:
[MM.Hash Argument List](https://github.com/MaynardMiner/MM.Hash/blob/master/StartMM.Coin_help.txt)

You add the arguments, then close the "". Here is an example setup, which is the basic setup on Windows:

`powershell -version 5.0 -noexit -executionpolicy bypass -windowstyle maximized -command "&.\MM.CoinW.ps1 -Timeout 1 -Delay 1 -RigName1 MMHash -StatsInterval 1 -Currency USD -CoinExchange LTC -Interval 260 -Location US -Auto_Algo Yes -Auto_Coin Yes -PoolName zergpool,ahashpool,blazepool,hashrefinery,phiphipool,zpool -Algorithm balloon,Cryptonight,cryptonightv7,phi2,hodl,lyra2re,Equihash,equihash192,ethash,daggerhashimoto,Aergo,AeriumX,Phi2,Yescrypt,YescryptR16,M7M,Neoscrypt,Allium,HMQ1725,Keccak,Lyra2z,Keccakc,Xevan,X16r,Hsr,X17,Blake2s,lyra2v2,Bitcore,X16s,Phi,Timetravel,Skunk,Tribus,Sib,Skein,Groestl,Nist5,c11,myr-gr -Proxy '' -Type NVIDIA1 -Wallet1 1DRxiWx6yuZfN9hrEJa3BDXWVJ9yyJU36i -PasswordCurrency1 BTC -Donate .5"`

Hive OS

You simple just add arguments to the MM.Hash.conf file. This is example of basic setup:

`-Timeout 1 -Delay 1 -RigName1 MMHash -StatsInterval 1 -Currency USD -CoinExchange LTC -Interval 260 -Location US -Auto_Algo Yes -Auto_Coin Yes -PoolName zergpool,ahashpool,blazepool,hashrefinery,phiphipool,zpool -Algorithm balloon,Cryptonight,cryptonightv7,phi2,hodl,lyra2re,Equihash,equihash192,ethash,daggerhashimoto,Aergo,AeriumX,Phi2,Yescrypt,YescryptR16,M7M,Neoscrypt,Allium,HMQ1725,Keccak,Lyra2z,Keccakc,Xevan,X16r,Hsr,X17,Blake2s,lyra2v2,Bitcore,X16s,Phi,Timetravel,Skunk,Tribus,Sib,Skein,Groestl,Nist5,c11,myr-gr -Proxy '' -Type NVIDIA1 -Wallet1 1DRxiWx6yuZfN9hrEJa3BDXWVJ9yyJU36i -PasswordCurrency1 BTC -Donate .5`

Launch is removed. It is just arguments.