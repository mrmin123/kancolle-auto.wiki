> #### Table of Contents
> * Current Event (2017 Winter)
>    * [E-1](#e-1)
>    * [E-2 Historical Route](#e-2-historical-route)
>    * [E-2 Last Dance](#e-2-last-dance)
>    * [E-3-Easy Boss Farm](#e-3-easy-boss-farm)
>    * [E-3 Last Dance](#e-3-last-dance)
> * Previous Events
>    * [2016 Fall](/mrmin123/kancolle-auto/wiki/Event-2016-Fall-configs)
>    * [2016 Summer](/mrmin123/kancolle-auto/wiki/Event-2016-Summer-configs)
>    * [2016 Spring](/mrmin123/kancolle-auto/wiki/Event-2016-Spring-configs)
>    * [2016 Winter](/mrmin123/kancolle-auto/wiki/Event-2016-Winter-configs)

### Current Event (2017 Winter)

#### E-1

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-1
CombinedFleet = False
Nodes = 3
NodeSelects:
Formations = line_ahead, line_ahead, line_ahead
NightBattles = False, False, False
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = True

[LBAS]
Enabled = True
EnabledGroups = 1
Group1Nodes = _node_lbas_E-1-B_1, _node_lbas_E-1-I_1
Group2Nodes:
Group3Nodes:
```

#### E-2 Historical Route

```
[Expeditions]
Enabled = true
Fleet2 = 
Fleet3 = 9998
Fleet4 = 9999

[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-2
CombinedFleet = True
Nodes = 4
NodeSelects:
Formations = combinedfleet_1, combinedfleet_4, combinedfleet_4, combinedfleet_4
NightBattles = False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0030
CheckFatigue = False
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1
Group1Nodes = _node_lbas_E-2-I_1, _node_lbas_E-2-M_1
Group2Nodes = 
Group3Nodes = 
```

#### E-2 Last Dance

```
[Expeditions]
Enabled = true
Fleet2 = 
Fleet3 = 9998
Fleet4 = 9999

[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-2
CombinedFleet = True
Nodes = 6
NodeSelects:
Formations = combinedfleet_1, combinedfleet_3, combinedfleet_4, combinedfleet_4, combinedfleet_4, combinedfleet_4
NightBattles = False, False, False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0030
CheckFatigue = False
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1
Group1Nodes = _node_lbas_E-2-J_1, _node_lbas_E-2-M_1
Group2Nodes = 
Group3Nodes = 
```

#### E-3-Easy Boss Farm

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 2-1
CombinedFleet = True
Nodes = 4
NodeSelects = _node_E-3-W
Formations = combinedfleet_4, combinedfleet_4, combinedfleet_3, combinedfleet_4
NightBattles = False, False, False, False
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0030
CheckFatigue = False
PortCheck = True
MedalStop = False
LastNodePush = False
```

#### E-3 Last Dance

```
[Expeditions]
Enabled = True
Fleet2 = 
Fleet3 = 9999
Fleet4 = 

[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 2-1
CombinedFleet = True
Nodes = 4
NodeSelects = _node_E-3-W
Formations = combinedfleet_4, combinedfleet_4, combinedfleet_3, combinedfleet_4
NightBattles = False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1, 2
Group1Nodes = _node_lbas_E-3-U_1, _node_lbas_E-3-U_2
Group2Nodes = _node_lbas_E-3-U_1, _node_lbas_E-3-U_2
Group3Nodes = 
```