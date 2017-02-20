[**&laquo; Back to current Event configs**](/mrmin123/kancolle-auto/wiki/Event-configs)

Please note that previous event configs may have old and deprecated configs no longer compatible with the current version of kancolle-auto. They are maintained here for historical and reference purposes.

> #### Table of Contents
> * [E-2 Node F](#e-2-node-f)
> * [E-3 Node D and F](#e-3-node-d-and-f)
> * [E-7 Node D](#e-7-node-d)

#### E-2 Node F

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-2
CombinedFleet = False
Nodes = 2
NodeSelects = _node_E-2-D
Formations = line_ahead, line_ahead
NightBattles = False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
SubmarineSwitch = False
CheckFatigue = True
PortCheck = True
MedalStop = False
```

#### E-3 Node D and F

```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 1-3
CombinedFleet = True
Nodes = 2
NodeSelects:
Formations = combinedfleet_4, combinedfleet_4
NightBattles = True, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
SubmarineSwitch = False
CheckFatigue = True
PortCheck = True
MedalStop = False
```

#### E-7 Node D
```
[Combat]
Enabled = True
FleetComp = 2
Area = E
Subarea = 3-2
CombinedFleet = True
Nodes = 2
NodeSelects = _node_E-7-D
Formations = combinedfleet_4, combinedfleet_4
NightBattles = False, True
RetreatLimit = 2
RepairLimit = 1
RepairTimeLimit = 0
SubmarineSwitch = False
CheckFatigue = True
PortCheck = True
MedalStop = False
```