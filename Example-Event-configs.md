> ##### Table of Contents
> * [2016 Fall](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-fall)
>    * [E-2](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-fall---e-2)
>    * [E-3](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-fall---e-3)
>    * [E-4 TP Phase](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-fall---e-4-tp-phase)
>    * [E-4](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-fall---e-4)
>    * [E-5 Node Unlock](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-fall---e-5-node-unlock)
>    * [E-5](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-fall---e-5)
> * [2016 Summer](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-summer)
>    * [E-1](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-summer---e-1)
>    * [E-2](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-summer---e-2)
>    * [E-4 Node I](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-summer---e-4-node-i)
>    * [E-4](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-summer---e-4)
> * [2016 Spring](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-spring)
>    * [E-2 Node F](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-spring---e-2-node-f)
>    * [E-3 Node D and F](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-spring---e-3-node-d-and-f)
>    * [E-7 Node D](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-spring---e-7-node-d)
> * [2016 Winter](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-winter)
>    * [E-3](/mrmin123/kancolle-auto/wiki/Example-Event-configs#2016-winter---e-3)

## Latest Event

### 2017 Winter

#### 2017 Winter - E-1 TP Phase

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 1-1
CombinedFleet: False
Nodes: 3
NodeSelects:
Formations: line_ahead, line_ahead, line_ahead
NightBattles: False, False, False
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush: True

[LBAS]
Enabled: True
EnabledGroups: 1
Group1Nodes: _node_lbas_E-1-B_1, _node_lbas_E-2-I_1
Group2Nodes:
Group3Nodes:
```

---

## Previous Events

Please note that previous event configs may have old and deprecated configs no longer compatible with the current version of kancolle-auto.

### 2016 Fall

#### 2016 Fall - E-2

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 1-2
CombinedFleet: False
Nodes: 5
NodeSelects: _node_E-2-K
Formations: line_ahead, diamond, line_ahead, diamond, line_ahead
NightBattles: False, False, False, False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush: False

[LBAS]
Enabled: True
EnabledGroups: 1
Group1Nodes: _node_lbas_E-2-O_1, _node_lbas_E-2-O_2
Group2Nodes:
Group3Nodes:
```

#### 2016 Fall - E-3

```
[Expeditions]
Enabled: True
Fleet2: 
Fleet3: 9999
Fleet4: 

[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 1-3
CombinedFleet: True
Nodes: 4
NodeSelects: _node_E-3-I
Formations: combinedfleet_1, combinedfleet_3, combinedfleet_3, combinedfleet_4
NightBattles: False, False, False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush: False
```

#### 2016 Fall - E-4 TP Phase

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-1
CombinedFleet: False
Nodes: 3
NodeSelects:
Formations: line_ahead
NightBattles: False, False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush: False
```

#### 2016 Fall - E-4

```
[Expeditions]
Enabled: True
Fleet2: 9999
Fleet3: 
Fleet4: 

[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-1
CombinedFleet: False
Nodes: 5
NodeSelects:
Formations: diamond, line_abreast, line_ahead, diamond, line_ahead
NightBattles: False, False, False, False, True
RetreatLimit: 2
RepairLimit: 0
RepairTimeLimit: 0030
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush: False
```

#### 2016 Fall - E-5 Node Unlock

```
[Expeditions]
Enabled: True
Fleet2: 
Fleet3: 9998
Fleet4: 

[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-2
CombinedFleet: True
Nodes: 6
NodeSelects: _node_E-5-H
Formations: combinedfleet_1, combinedfleet_3, combinedfleet_4, combinedfleet_4, combinedfleet_3, combinedfleet_4
NightBattles: False, False, False, False, False, True
RetreatLimit: 2
RepairLimit: 0
RepairTimeLimit: 0030
CheckFatigue = False
PortCheck = True
MedalStop = False
LastNodePush: False

[LBAS]
Enabled: True
EnabledGroups: 1, 2, 3
Group1Nodes: 
Group2Nodes: _node_lbas_E-5-A_1, _node_lbas_E-5-A_2
Group3Nodes: _node_lbas_E-5-A_1, _node_lbas_E-5-A_2
```

#### 2016 Fall - E-5
```
[Expeditions]
Enabled: True
Fleet2: 
Fleet3: 9999
Fleet4: 38

[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-2
CombinedFleet: True
Nodes: 5
NodeSelects:
Formations: combinedfleet_4, combinedfleet_3, combinedfleet_4, combinedfleet_3, combinedfleet_4
NightBattles: False, False, False, False, True
RetreatLimit: 2
RepairLimit: 0
RepairTimeLimit: 0030
CheckFatigue = False
PortCheck = True
MedalStop = False
LastNodePush: False

[LBAS]
Enabled: True
EnabledGroups: 1, 2, 3
Group1Nodes: 
Group2Nodes: _node_lbas_E-5-T_1, _node_lbas_E-5-T_2
Group3Nodes: _node_lbas_E-5-O_1, _node_lbas_E-5-O_2
```

### 2016 Summer

#### 2016 Summer - E-1

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 1-1
CombinedFleet: False
Nodes: 4
NodeSelects: 
Formations: line_abreast, line_abreast, line_ahead, line_abreast
NightBattles: False, False, False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue = True
PortCheck = True
MedalStop = False
LastNodePush: False
```

#### 2016 Summer - E-2

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 1-2
CombinedFleet: False
Nodes: 5
NodeSelects: 
Formations: line_abreast, line_ahead, diamond, line_ahead, line_ahead
NightBattles: False, False, False, False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue: True
PortCheck: True
MedalStop: False
LastNodePush: False

[LBAS]
Enabled: True
EnabledGroups: 1
Group1Nodes: _node_lbas_E-2-I_1, _node_lbas_E-2-I_2
Group2Nodes:
Group3Nodes:
```

#### 2016 Summer - E-4 Node I

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-1
CombinedFleet: True
Nodes: 2
NodeSelects: _node_E-4-E
Formations: combinedfleet_4, combinedfleet_4
NightBattles: False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue: True
PortCheck: True
MedalStop: False
LastNodePush: False

[LBAS]
Enabled: True
EnabledGroups: 1, 2, 3
Group1Nodes: _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group2Nodes: _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group3Nodes:
```

#### 2016 Summer - E-4

```
[Expeditions]
Enabled: True
Fleet2: 
Fleet3: 9999
Fleet4: 

[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-1
CombinedFleet: True
Nodes: 6
NodeSelects: _node_E-4-E
Formations: combinedfleet_4, combinedfleet_4, line_ahead, combinedfleet_3, combinedfleet_3, combinedfleet_4
NightBattles: False, False, False, False, False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue: True
PortCheck: True
MedalStop: False
LastNodePush: False

[LBAS]
Enabled: True
EnabledGroups: 1, 2, 3
Group1Nodes: _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group2Nodes: _node_lbas_E-4-I_1, _node_lbas_E-4-I_2
Group3Nodes: _node_lbas_E-4-M_1, _node_lbas_E-4-Q_1
```


### 2016 Spring

#### 2016 Spring - E-2 Node F

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 1-2
CombinedFleet: False
Nodes: 2
NodeSelects: _node_E-2-D
Formations: line_ahead, line_ahead
NightBattles: False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue = True
PortCheck = True
MedalStop = False
```

#### 2016 Spring - E-3 Node D and F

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

#### 2016 Spring - E-7 Node D
```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 3-2
CombinedFleet: True
Nodes: 2
NodeSelects: _node_E-7-D
Formations: combinedfleet_4, combinedfleet_4
NightBattles: False, True
RetreatLimit: 2
RepairLimit: 1
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue = True
PortCheck = True
MedalStop = False
```


### 2016 Winter

#### 2016 Winter - E-3

```
[Combat]
Enabled: True
FleetComp: 2
Area: E
Subarea: 2-1
CombinedFleet: True
Nodes: 4
NodeSelects: _node_E-3-K
Formations: combinedfleet_4, combinedfleet_3, combinedfleet_4, combinedfleet_4
NightBattles: False, False, True, True
RetreatLimit: 2
RepairLimit: 0
RepairTimeLimit: 0
SubmarineSwitch: False
CheckFatigue = True
PortCheck = True
MedalStop = False
```