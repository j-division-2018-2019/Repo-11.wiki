# OBJECTIVES

1)user friendly

2)stability

3)safety

4)safety of cargo

# WEIGHTAGE

| objectives | weightage|
|------------| ---------|
|user friendly | 6 |
|stability | 8 |
|safety | 7 |
|safety of cargo | 5 |
|cost | 5 |

# PUGH CHART

|OBJECTIVE | WEIGHTAGE | DESIGN IDEA 1 | DESIGN IDEA 2 | DESIGN IDEA 3 | DESIGN IDEA 4|
|-----------|---------------|---------------|---------------|--------------|----------|
|USER FRIENDLY | 6 | + | DATUM | 0 | + |
|STABILITY | 8 | 0 | DATUM | ++ | - |
|SAFETY | 7 | - | DATUM | + | 0 |
|SAFETY OF CARGO |  5 | -- | DATUM  | ++ | 0 |
|COST | 5 | + | DATUM | 0 | + |
|+ SCORE |  | 11 | 0 | 33 | 11 |
|- SCORE |  | -17 | 0 | 0 | 8 |
|TOTAL |  |  -6 | 0 | 33 | 3 |

# JUSTIFICATION

| DESIGN NUMBER | OBJECTIVE | SCORE GIVEN | JUSTIFICATION |
|---------------|-----------|-------------|---------------|
| 1. | USER FRIENDLY | 6 | it has only DC motors and it easy to use for the user |
|-| STABILITY | 0 | as it works on the 2 wheels it may lose the balance so we don't think it is stable |
|-| SAFETY | -7 | it may vibrate when it is moving |
|-| SAFETY OF CARGO | -10 | it has no particular compartment to store the cargo so it may fall down when it starts to  move |
|-| COST | 5 | as it requires only DC motors so it may cheaper than the other |
| 2. | USER FRIENDLY | 0 | - |
|-| STABILITY | 0 | - |
|-| SAFETY | 0 | - |
|-| SAFETY OF CARGO | 0 | - |
|-| COST | 0 | - |
| 3. | USER FRIENDLY | 0 | As we compared to the another one it is same as to the another one in the case of user friendly |
|-| STABILITY | 16 | it is highly stable because it has a beam and clamps to move |
|-| SAFETY | 7 | it has no sharp edges as compared to the datum it has sharp edges |
|-| SAFETY OF CARGO | 10 | it has a separate compartment to store the cargo  |
|-| COST | 0 | cost may equal as we compared to the another one because it also requires motors,metal etc.. |
| 4. | USER FRIENDLY | -6 | it is tough to handle for the user because it has four robotic hands it may not work properly when it is moving |
|-| STABILITY | -8 | due to the robotic hands used it may slip from the rope when it is moving so it is not stable |
|-| SAFETY | 0 | it has sharp edges |
|-| SAFETY OF CARGO | 0 | it has no separate compartment to store the cargo |
|-| COST | 5 | it doesn't requires any costly material |

# CLUSTERED GLASS BOX

[
![img-20190228-wa0008](https://user-images.githubusercontent.com/47118028/53544315-a77bb880-3b4b-11e9-8a6f-556c7bf71ebf.jpg)
](url)

# SUBSYSTEM LIST

1) Picking and unpicking unit
2) Movement unit

# INTERACTION BETWEEN SUBSYSTEMS

| SB1 | SB2 |
|-----|-----|
| Data | 0 |
| Material | 1 |
| Energy | 0 |
| Spatial | 1 |

## Justification

PICKING AND UNPICKING UNIT to MOVEMENT UNIT(MATERIAL):The picked cargo is transfer to the movement unit for shifting it from one building to another building.

PICKING AND UNPICKING UNIT to MOVEMENT UNIT(SPATIAL):These both systems are connected spatially by one degree of freedom.


| SB2 | SB1 |
|-----|-----|
| Data | 1 |
| Material | 1 |
| Energy | 0 |
| Spatial | 1 | 

## Justification

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(DATA):After shifting the cargo to the respective destination, the signal is passed through the user interface unit to this unit.

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(MATERIAL):Shifted cargo is ready to unpick.

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(SPATIAL):Both the units are joined spatially by two degrees of freedom.

