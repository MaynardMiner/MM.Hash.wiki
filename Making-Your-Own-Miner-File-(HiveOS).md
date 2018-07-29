**Making Your Own Miner File**

There are effectively two versions of miners files- Linux and Windows. I will start with providing an example linux file below, and detailing what each item means, and what needs to set in order for it to work.

           (1)         (2)                    (3)  
$Path = ".\Bin\tpruvot-Linux-CCDevices1\ccminer-NVIDIA1"
                                                 (4)
$Uri = "https://github.com/MaynardMiner/MM.Compiled-Miners/releases/download/v1.0/tpruvot-9-1.zip"
          (5)
$Build = "Zip"
                    (6)
if($CCDevices1 -ne ''){$Devices = $CCDevices1}
if($GPUDevices1 -ne ''){$Devices = $GPUDevices1}
                         (Do Not Modify)
$Name = (Get-Item $script:MyInvocation.MyCommand.Path).BaseName

#Algorithms
#Lyra2v2 
#Keccak
#Skunk
#Tribus
#Phi
#Keccakc
#Quark (Not Used)
#X12
#Phi
#Sib
                 (7)
$Commands = [PSCustomObject]@{
"Lyra2v2" = ''
"Qubit" = ''
"Keccak" = ''
"Blakecoin" = ''
"Skunk" = ''
"Tribus" = ''
"Keccakc" = ''
"X12" = ''
"Phi" = ''
"Sib" = ''
"Phi2" = ''
"Allium" = ''
}
                                              (8)
$Commands | Get-Member -MemberType NoteProperty | Select-Object -ExpandProperty Name | ForEach-Object {
  if($Algorithm -eq "$($Pools.(Get-Algorithm($_)).Algorithm)")
   {
        [PSCustomObject]@{
        Symbol = (Get-Algorithm($_))
                         (9)
        MinerName = "ccminer-NVIDIA1"
                  (10)
	Type = "NVIDIA1"
            (Do Not Touch)
        Path = $Path
           (Do Not Touch)
        Devices = $Devices
              (11)
        DeviceCall = "ccminer"
                                                          (12)
        Arguments = "-a $_ -o stratum+tcp://$($Pools.(Get-Algorithm($_)).Host):$($Pools.(Get-Algorithm($_)).Port) -b 0.0.0.0:4068 -u $($Pools.(Get-Algorithm($_)).User1) -p $($Pools.(Get-Algorithm($_)).Pass1) $($Commands.$_)"
                                  (Do Not Touch)
        HashRates = [PSCustomObject]@{(Get-Algorithm($_)) = $Stats."$($Name)_$(Get-Algorithm($_))_HashRate".Day}
                                  (Do Not Touch)
	Selected = [PSCustomObject]@{(Get-Algorithm($_)) = ""}
                                  (Do Not Touch)
	MinerPool = "$($Pools.(Get-Algorithm($_)).Name)"
         (13)
	Port = 4068
           (14)
        API = "Ccminer"
          (Do Not Touch)
        Wrap = $false
        URI = $Uri
        BUILD = $Build
        }
      }
    }

                                                (15)
$Pools.PSObject.Properties.Value | Where-Object {$Commands."$($_.Algorithm)" -ne $null} | ForEach {
        if("$($_.Coin)" -eq "Yes")
        {
        [PSCustomObject]@{
         Symbol = $_.Symbol
         MinerName = "ccminer-NVIDIA1"
         Type = "NVIDIA1"
         Path = $Path
         Devices = $Devices
         DeviceCall = "ccminer"
         Arguments = "-a $($_.Algorithm) -o stratum+tcp://$($_.Host):$($_.Port) -b 0.0.0.0:4068 -u $($_.User1) -p $($_.Pass1) $($Commands.$($_.Algorithm))"
         HashRates = [PSCustomObject]@{$_.Symbol = $Stats."$($Name)_$($_.Symbol)_HashRate".Day}
         API = "Ccminer"
         Selected = [PSCustomObject]@{$($_.Algorithm) = ""}
	MinerPool = "$($Pools.(Get-Algorithm($_)).Name)"
         Port = 4068
         Wrap = $false
         URI = $Uri
         BUILD = $Build
         }
        }


Key:

(1) Is miner Bin folder. There is where you would place your custom miner file if you are inserting it manually.
(2) Name Of Miner Miner File That Is Located In Bin Folder. If you are downloading miner- Don't worry. It will change name for you. If not downloading, ensure that name of file in bin folder matches (2). You must have a separate Bin folder for each Device type you are using. So if you are using -Type NVIDIA1,NVIDIA2 you would need to have two miner folders, one for Device group1, one for Device group2. Both need to be named differently, as you can see from my own naming scheme.
(3) This is important. This is the name of miner file. The miner program you are adding needs to have three things:
    (a.) If miner file was added manually- It must have a naming pattern of [Minername]-[MinerDeviceGroup].If the miner program be default has a longer name, you will have to rename it to a shorter one, with -[MinerDeviceGroup] added to it.
    (b.) If you are setting it up to download miner program. Then the name of the miner from that program should match [MinerName] without -[MinerDeviceGroup] attached to it. so if you are downloading ccminer, The miner will download and extract ccminer, then add -NVIDIA1 to it for you. Making it 'ccminer-NVIDIA1' which will match $Path.
    (c.) The full name of program must no exceed 15 characters! This is important! So if you used 'ccminer-z-NVIDIA1', it would not work, as it is 17 characters total. You have to change the program name to have 15 or less characters, such as 'ccminer-NVIDIA1'.
    (d.) If you are dividing your miner- You must have a seperate file for each device group. Each device group must have a seperate end path. That is why 'ccminer-NVIDIA1' is used. If you were using -Type NVIDIA1,NVIDIA2 you would need another file that would have 'ccminer-NVIDIA2' as the end path of miner.
(4) This is the url telling the miner where to download the miner file from. I reccommend the download link be a .zip file. Sites that do not generate direct links (such as google docs or megashared) will not work, not unless the link leads to directly downloading miner.

(6) Devices- I would not recommend playing with this. This tells the miner internally what devices to use. Instead, simply specify [-devices] argument needed for miner in the Algorithm 'commands'(7) if you want to divide up miner, and don't use -GPUDevices or -[CC,EWBF,DSTM,Clay]Devices when launching.

(7) Commands- This section tells the miner what algorithms to use, and special arguments if they are required. If you wanted to change intensity for Tribus, you would append "Tribus" = '' to "Tribus" = '-i 20'. To add algorithms to MM.Hash, see "Adding Algorithms" wiki section.

(8) Algorithm Launch- section (8) and (12) specify the launch pattern for algorithms or coins. section (8) is specifically for Algorithms.

(9) As in the example- Minername must match the name of program.

(10) Device Type- This tells the miner which device this miner file is for. If you are making a miner file for NVIDIA1, you would specify NVIDIA1. If you are dividing your miner, and using -Type NVIDIA1,NVIDIA2, then you need to have a seperate miner file for NVIDIA2, and the "Type" in this line would change to NVIDIA2.

(11) Device Call- This tells miner what type of miner it is using. Currently the options are: ccminer,ewbf,dstm, and claymore. If you are trying to import an entirely new miner, I would recommend trying to use ccminer first. However, MM.Hash may not be able to run this miner. Making miner files has limitations. Contact developer if you want a newer miner added.

(12) Miner arguments. This is where you might have to put a little coding know-how to work. This format in the example, however, should work for any ccminer in existence. If you want to add a ccminer- Just copy/paste this entire line. If you want to add additional arguments, add it to the commands section. The only thing you may need to change in this line, is if you are adding multiple devices- Change [4068] port to the device port you wish to use. Change [user1 pass1] lines to the corresponding device group (Example: -Type NVIDIA2) requires [user2 pass2] instead of [user1 pass1]

(13) Port- this tells MM.Hash internally what port it needs to check. It should match port that was used to launch (12).

(14) API- Currently, the only options you can try are "dstm" "claymore" "ewbf" and "ccminer". I have a few more. You can check IncludeCoin.ps1 to see all the API I use, but these are currently the only ones I know to be working correctly.

(15) This is the section for coins. It has all the same options as alogrithms, only the object calling is different if you compare the two. The same rules however apply for the below lines as (9),(10),(11),(12),(13),(14). However you need to maintain the special formatting needed for coins.