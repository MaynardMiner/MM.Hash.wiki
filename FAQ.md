"Why are algorithms disappearing from my screen"

If you see algorithms disappear- This is why: Algorithm pricing is always valued higher than coin pricing. So let's say this: 
lyra2z = 1.00 a day on zergpool 
lyra2v2 = .98 a day on zergpool 

Miner selects lyra2z as the most profitable algorithm. 

It then downloads coin data:
Mano .97 
IFX .96 
CRS .95 

It selects Mano to be the most profitable choice to mine. However Lyra2v2 is supposedly rumored to be .98 So if I added Lyra2v2 to the GUI- it would be higher on the list that MANO. So I made it so that if you select -Favor_Coins -Yes it will remove Lyra2v2 or any other algorithms from the list that are valued above the coin that was selected so that MANO is on top. 

But wait you say? Why is Lyra2v2 higher than than MANO? 

There are lots of reasons why this can be the case: API calls at different times, from my knowledge of Yiimp source code, it appears that algorithm pricing and coin pricing are loaded into api at different times, so they can have slightly different values, and other possible reasons which can be suspect.

So miner is NOT dropping algorithms in profit calculation. It IS dropping algorithms on GUI display.