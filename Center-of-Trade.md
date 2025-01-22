Center of trade is a place on province that is used to manage trade. 
There are minimum 20 and max 30 CoT during game on map. 

How to sent merchant ?
* Select COT
* Game will show path from your capitol to this CoT
* Path will be based on min cost to get merchant to this Cot

Merchant cost ?
* Cost of terrain
** Water tiles = 1
** Ocean tiles = 3
* Owner of province
** Own terrain = 0.5
** Neutral terrain = 1.0
** Other country terrain = 2.0
** Other country terrain with trade agreement = 0.75
** Other country terrain with trade embargo = 3.0
* Country tariffs low / medium / high is 0.5 / 1.0 / 2.0
* Other country is at war = 3.0
* Province is looted = 5.0
* Province owner stability from   -3 = 2, -2 = 1.5, -1 0 +1 = 1.0, +2 = 0.75, +3 = 0.5
* Province has Building = Roads 0.75 

How merchant logic works ?
* Once merchant is sent to CoT it will recalculate its cost every turn
* Merchant will stay at CoT for 12 months (variable)
* It will earn money based on formula = COT VALUE / number of merchants and max 25%
* Country policies may impact trade income
* Trade technology may impact trade income

Does merchant compete in COT ?
* At the moment no

What is COT power ?
* Its a value from 1 to 6 that is used to calculate how much it will attract provinces
* COT with value of 1 is 50% weaker then COT with power of 6
* COT assignment is recalculated every month