> ####Table of Contents
> * [General section](/mrmin123/kancolle-auto/wiki/Example-configs#general)
> * [ScheduledSleep section](/mrmin123/kancolle-auto/wiki/Example-configs#scheduledsleep)
> * [Expeditions section](/mrmin123/kancolle-auto/wiki/Example-configs#expeditions)
> * [PvP section](/mrmin123/kancolle-auto/wiki/Example-configs#pvp)
> * [Combat section](/mrmin123/kancolle-auto/wiki/Example-configs#combat)
>    * [2-3 Orel Cruise](/mrmin123/kancolle-auto/wiki/Example-configs#example-1-orel-cruising)
>    * [3-2-A grind](/mrmin123/kancolle-auto/wiki/Example-configs#example-2-3-2-a-grind)
>    * [1-5 Monthly](/mrmin123/kancolle-auto/wiki/Example-configs#example-3-1-5-monthly)
>    * [2-5 Monthly](/mrmin123/kancolle-auto/wiki/Example-configs#example-4-2-5-monthly---north-route)
>    * [3-5 Monthly](/mrmin123/kancolle-auto/wiki/Example-configs#example-5-3-5-monthly---north-route)
> * [Quests section](/mrmin123/kancolle-auto/wiki/Example-configs#quests)

## 2016 Spring

#### E-2 Node D and F Farm

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 1-3
CombinedFleet: True
Nodes: 2
NodeSelects:
Formations: combinedfleet_4, combinedfleet_4
NightBattles: True, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue = True
PortCheck = True
MedalStop = False
```


## 2016 Winter

#### E-3 Boss HP bar farm

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-1
CombinedFleet: True
Nodes: 4
NodeSelects: _node_E-3-K
Formations: combinedfleet_4, combinedfleet_3, combinedfleet_4, combinedfl
NightBattles: False, False, True, True
RetreatLimit: 2
RepairLimit: 0
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue = True
PortCheck = True
MedalStop = False
```