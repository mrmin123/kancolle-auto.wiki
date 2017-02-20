[**&laquo; Back to current Event configs**](/mrmin123/kancolle-auto/wiki/Event-configs)

Please note that previous event configs may have old and deprecated configs no longer compatible with the current version of kancolle-auto. They are maintained here for historical and reference purposes.

> #### Table of Contents
> * [E-2](#e-2)
> * [E-3](#e-3)
> * [E-4 TP Phase](#e-4-tp-phase)
> * [E-4](#e-4)
> * [E-5 Node Unlock](#e-5-node-unlock)
> * [E-5](#e-5)

#### E-2

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-2
CombinedFleet = False
Nodes = 5
NodeSelects = _node_E-2-K
Formations = line_ahead, diamond, line_ahead, diamond, line_ahead
NightBattles = False, False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1
Group1Nodes = _node_lbas_E-2-O_1, _node_lbas_E-2-O_2
Group2Nodes:
Group3Nodes:
```

#### E-3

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
Subarea = 1-3
CombinedFleet = True
Nodes = 4
NodeSelects = _node_E-3-I
Formations = combinedfleet_1, combinedfleet_3, combinedfleet_3, combinedfleet_4
NightBattles = False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False
```

#### E-4 TP Phase

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 2-1
CombinedFleet = False
Nodes = 3
NodeSelects:
Formations = line_ahead
NightBattles = False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False
```

#### E-4

```
[Expeditions]
Enabled = True
Fleet2 = 9999
Fleet3 = 
Fleet4 = 

[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 2-1
CombinedFleet = False
Nodes = 5
NodeSelects:
Formations = diamond, line_abreast, line_ahead, diamond, line_ahead
NightBattles = False, False, False, False, True
RetreatLimit = 2
RepairLimit = 0
RepairTimeLimit = 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False
```

#### E-5 Node Unlock

```
[Expeditions]
Enabled = True
Fleet2 = 
Fleet3 = 9998
Fleet4 = 

[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 2-2
CombinedFleet = True
Nodes = 6
NodeSelects = _node_E-5-H
Formations = combinedfleet_1, combinedfleet_3, combinedfleet_4, combinedfleet_4, combinedfleet_3, combinedfleet_4
NightBattles = False, False, False, False, False, True
RetreatLimit = 2
RepairLimit = 0
RepairTimeLimit = 0030
CheckFatigue = False
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1, 2, 3
Group1Nodes = 
Group2Nodes = _node_lbas_E-5-A_1, _node_lbas_E-5-A_2
Group3Nodes = _node_lbas_E-5-A_1, _node_lbas_E-5-A_2
```

#### E-5
```
[Expeditions]
Enabled = True
Fleet2 = 
Fleet3 = 9999
Fleet4 = 38

[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 2-2
CombinedFleet = True
Nodes = 5
NodeSelects:
Formations = combinedfleet_4, combinedfleet_3, combinedfleet_4, combinedfleet_3, combinedfleet_4
NightBattles = False, False, False, False, True
RetreatLimit = 2
RepairLimit = 0
RepairTimeLimit = 0030
CheckFatigue = False
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1, 2, 3
Group1Nodes = 
Group2Nodes = _node_lbas_E-5-T_1, _node_lbas_E-5-T_2
Group3Nodes = _node_lbas_E-5-O_1, _node_lbas_E-5-O_2
```