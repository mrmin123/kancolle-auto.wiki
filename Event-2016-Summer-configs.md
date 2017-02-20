[**&laquo; Back to current Event configs**](/mrmin123/kancolle-auto/wiki/Event-configs)

Please note that previous event configs may have old and deprecated configs no longer compatible with the current version of kancolle-auto. They are maintained here for historical and reference purposes.

> #### Table of Contents
> * [E-1](#e-1)
> * [E-2](#e-2)
> * [E-4 Node I](#e-4-node-i)
> * [E-4](#e-4)

#### E-1

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-1
CombinedFleet = False
Nodes = 4
NodeSelects = 
Formations = line_abreast, line_abreast, line_ahead, line_abreast
NightBattles = False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
SubmarineSwitch = False
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False
```

#### E-2

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-2
CombinedFleet = False
Nodes = 5
NodeSelects = 
Formations = line_abreast, line_ahead, diamond, line_ahead, line_ahead
NightBattles = False, False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
SubmarineSwitch = False
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1
Group1Nodes = _node_lbas_E-2-I_1, _node_lbas_E-2-I_2
Group2Nodes:
Group3Nodes:
```

#### E-4 Node I

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 2-1
CombinedFleet = True
Nodes = 2
NodeSelects = _node_E-4-E
Formations = combinedfleet_4, combinedfleet_4
NightBattles = False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
SubmarineSwitch = False
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1, 2, 3
Group1Nodes = _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group2Nodes = _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group3Nodes:
```

#### E-4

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
Nodes = 6
NodeSelects = _node_E-4-E
Formations = combinedfleet_4, combinedfleet_4, line_ahead, combinedfleet_3, combinedfleet_3, combinedfleet_4
NightBattles = False, False, False, False, False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
SubmarineSwitch = False
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush = False

[LBAS]
Enabled = True
EnabledGroups = 1, 2, 3
Group1Nodes = _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group2Nodes = _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group3Nodes = _node_lbas_E-4-M_1, _node_lbas_E-4-Q_1
```