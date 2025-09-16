---
marp: true
theme: default
math: mathjax
# class: invert
paginate: true
style: |
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }

---
# Blackoil Reservoir Simulation with ECLIPSE
Amedeka Emperor
GitHub: 
Email: amedekaemperor@gmail.com
Net-Zero Carbon Emission Lab, KNUST

![bg right height:2.2in](img3.png)

---
# Contents
- Basic concepts
- Flow models
- Case study
- ECLIPSE - RUNSPEC
- ECLIPSE - GRID
- ECLIPSE - PROPS
- ECLIPSE - REGIONS & SOLUTION
- ECLIPSE - SUMMARY
- ECLIPSE - SCHEDULE

---
## Basic concepts
* Oil, gas and water coexist in the pore volume under isothermal conditions: $S_o+S_w+S_g=1$

* Oil phase properties are affected by pressure and solution gas-oil ratio.


![bg right height:5in](img1.png)

---
## Basic concepts
* The ability of the porous media to transmit any phase is described by the relative permeability of that phase. 

* Relative permeability is a function of saturation: $k_{r}=\text{f}(S)$

![bg right height:5in](img2.png)

---
## Basic concepts
* The coexistence of more than one phase in the capillary size pores of the reservoir affects fluid displacement.

* Surface tension between the fluids and the curvature of the interface gives rise to capillary pressure.

* The capillary pressure between any two phases is a function of the wetting phase: $P_{cow}=\text{f}(S_w)=P_o-P_w$

---
## Basic concepts
* The oil component is contained in the oil phase, the water component is contained in the water phase, and the gas component is distributed between the oil phase as solution gas and the gas phase as free gas.

* Darcy's law volumetric flow rate of phase $p=o, w, g$ from block $i-1$ to $i$:
$$
u_x=\frac{k_x k_{rp}}{\mu_p} \left[\frac{p_{i-1}-p_i}{\Delta x}\right]
$$

---
## Flow models
* Any of the components $c=o, w, fg$, and $sg$ may enter block $i$:
$$
m_{c}|_{x_{i-1/2}}-m_{c}|_{x_{i+1/2}}+m_{sc_i}=m_{ca_i}
$$

![bg right height:3in](img4.png)

---
## Flow models
* Mass rate, $w=m/t = \rho u A$
* Density, $\rho = m/V_p$
* Pore volume, $V_p = V_b \phi S$
* Formation volume factor, $B=\rho_{sc}/\rho$
$$
\begin{align}
\int_{t^n}^{t^{n+1}} w_{cx}|_{x_{i-1/2}} dt - \int_{t^n}^{t^{n+1}} w_{cx}|_{x_{i+1/2}} + \int_{t^n}^{t^{n+1}} q_{cm_i} dt &= m_{ca_i}\\

\int_{t^n}^{t^{n+1}} \left(\frac{u_x A_x}{B_c}\right)_{cx}\Big|_{x_{i-1/2}} dt - \int_{t^n}^{t^{n+1}} \left(\frac{u_x A_x}{B_c}\right)_{cx}\Big|_{x_{i+1/2}} + \int_{t^n}^{t^{n+1}} q_{sc_i} dt &= V_{b_i} \left[ \left(\frac{\phi S_c}{B_c}\right)_i^{n+1} - \left(\frac{\phi S_c}{B_c}\right)_i^n \right]\\

\end{align}
$$

---
## Flow models
$$
\begin{align}

\int_{t^n}^{t^{n+1}} \left(\frac{k_x A_x k_r \Delta p}{\mu_c B_c\Delta x}\right)_{cx}\Big|_{x_{i-1/2}} dt - \int_{t^n}^{t^{n+1}} \left(\frac{k_x A_x k_r \Delta p}{\mu_c B_c\Delta x}\right)_{cx}\Big|_{x_{i+1/2}} + \int_{t^n}^{t^{n+1}} q_{sc_i} dt &= V_{b_i} \left[ \left(\frac{\phi S_c}{B_c}\right)_i^{n+1} - \left(\frac{\phi S_c}{B_c}\right)_i^n \right]\\

\int_{t^n}^{t^{n+1}} T_{cx_{i-1/2}} [p_{c_i}-p_{c_{i-1}}] dt + \int_{t^n}^{t^{n+1}} T_{cx_{i+1/2}} [p_{c_i}-p_{c_{i+1}}] dt+ \int_{t^n}^{t^{n+1}} q_{sc_i} dt &= V_{b_i} \left[ \left(\frac{\phi S_c}{B_c}\right)_i^{n+1} - \left(\frac{\phi S_c}{B_c}\right)_i^n \right]\\

T_{cx_{i\mp1/2}}=\left(\frac{k_x A_x k_r}{\mu_c B_c\Delta x}\right)_{cx}\Big|_{x_{i\mp1/2}}

\end{align}
$$

---
## Flow models
* Discretization (Implicit)
$$
\begin{align}

 T_{cx_{i-1/2}}^{n+1} (p_{c_i}^{n+1}-p_{c_{i-1}}^{n+1}) + T_{cx_{i+1/2}} (p_{c_i}^{n+1}-p_{c_{i+1}}^{n+1})+ q_{sc_i}^{n+1} &= \frac{V_{b_i}}{\Delta t} \left[ \left(\frac{\phi S_c}{B_c}\right)_i^{n+1} - \left(\frac{\phi S_c}{B_c}\right)_i^n \right]\\

\end{align}
$$

---
## Flow models
* For oil component
$$
\begin{align}

 T_{ox_{i-1/2}}^{n+1} (p_{o_i}^{n+1}-p_{o_{i-1}}^{n+1}) + T_{ox_{i+1/2}} (p_{o_i}^{n+1}-p_{o_{i+1}}^{n+1})+ q_{so_i}^{n+1} = \\ \frac{V_{b_i}}{\Delta t} \left[ \left(\frac{\phi (1-S_w-S_g)}{B_o}\right)_i^{n+1} - \left(\frac{\phi (1-S_w-S_g)}{B_o}\right)_i^n \right]\\

\end{align}
$$

---
## Flow models
* For water component
$$
\begin{align}

 T_{wx_{i-1/2}}^{n+1} \left[(p_{o_i}^{n+1}-p_{o_{i-1}}^{n+1}) - (p_{cow_i}^{n+1}-p_{cow_{i-1}}^{n+1})\right] + \\ T_{wx_{i-1/2}}^{n+1} \left[(p_{o_i}^{n+1}-p_{o_{i+1}}^{n+1}) - (p_{cow_i}^{n+1}-p_{cow_{i+1}}^{n+1})\right] + q_{sw_i}^{n+1} = \\ \frac{V_{b_i}}{\Delta t}\left[ \left(\frac{\phi S_w}{B_w}\right)_i^{n+1} - \left(\frac{\phi S_w}{B_w}\right)_i^n \right]\\

\end{align}
$$

---
## Flow models
* For gas component
$$
\begin{align}

 T_{gx_{i-1/2}}^{n+1} \left[(p_{g_i}^{n+1}-p_{g_{i-1}}^{n+1}) + (p_{cgo_i}^{n+1}-p_{cgo_{i-1}}^{n+1})\right] +  T_{gx_{i-1/2}}^{n+1} \left[(p_{g_i}^{n+1}-p_{g_{i+1}}^{n+1}) + (p_{cgo_i}^{n+1}-p_{cgo_{i+1}}^{n+1})\right] \\ + (T_{ox_{i-1/2}}^{n+1}R_s) (p_{o_i}^{n+1}-p_{o_{i-1}}^{n+1})+ q_{sg_i}^{n+1} = \\ \frac{V_{b_i}}{\Delta t}\left[ \left(\frac{\phi S_g}{B_g}\right)_i^{n+1} - \left(\frac{\phi S_g}{B_g}\right)_i^n  +\left(\frac{\phi (1-S_w-S_g)}{B_o}\right)_i^{n+1} - \left(\frac{\phi (1-S_w-S_g)}{B_o}\right)_i^n\right]\\

\end{align}
$$

---
## Case study
A two-phase (water/oil) three-dimensional reservoir of size 2500' x 2500' x 150' with Depth of reservoir top: 8000 ft, Initial pressure at 8075': 4500 psia, Porosity: 0.20, Permeability in x direction: 200 mD for 1st and 3rd layers and 1000 mD for 2nd layer,
in y direction: 150 mD for 1st and 3rd layers and 800 mD for 2nd layer and in z direction: 20 mD for 1st and 3rd layers and 100 mD for 2nd layer. Rock compressibility at 4500 psia: 4E-06 psi-1, Oil density at surface conditions: 49 lbs/cf, Water density: 63 lbs/cf and Gas density: 0.01 lbs/cf. The oil-water contact is below the reservoir (8,500 ft), with zero capillary pressure at the contact. Drill a producer PROD, belonging to group G1, in Block No. (1, 1) and an injector INJ, belonging to group G2, in Block No. (5, 5). The inside diameter of the wells is 8". Perforate both the producer and the injector in all three layers. Produce at the gross rate of 10,000 stb liquid/day and inject 11,000 stb water/day. 

---
## Case study
The producer has a minimum bottom hole pressure limit of 2,000 psia, while the bottom hole pressure in the injector cannot exceed 10,000 psia. Start the simulation on 1st January 2007, and use 10 time steps of 200 days each.

<div class="columns">
<div>

Table 1 for 200mD
| Sw | Krw | Krow | Pcow |
|----|-----|------|------|
|0.25*| 0.0 | 0.9  | 9.0  |
|0.5 | 0.2 | 0.3  | 1.8  |
|0.7 | 0.4 | 0.1  | 0.45 |
|0.8 | 0.55| 0.0  | 0.22 |

</div>

<div>

Table 2 for 1000mD

| Sw | Krw | Krow | Pcow |
|----|-----|------|------|
|0.15*| 0.0 | 0.9  | 4.0  |
|0.45 | 0.2 | 0.3  | 0.8  |
|0.68 | 0.4 | 0.1  | 0.2  |
|0.8 | 0.55| 0.0  | 0.1  |

</div>
</div>


---
## ECLIPSE - RUNSPEC
* A commercial fully implicit simulator.
* The program is designed to use an ASCII text file (datafile), usually specified as : *.DATA.
* The datafile is subdivided into sections: RUNSPEC, GRID, EDIT, PROPS, REGIONS, SOLUTION, SUMMARY, SCHEDULE.
* RUNSPEC section has two main purposes: memory allocation and model specification.

---

```php
RUNSPEC

TITLE
3D 2-Phase
/

-- Grid dimensions: NX, NY, NZ
DIMENS
5 5 3 /

-- Active phases
OIL
WATER
/

-- Unit system
FIELD
/

```
---
```php

-- Well/connection/group limits:
-- max wells, max connections per well, max groups, max wells per group
WELLDIMS
2 3 2 1 /

-- Table limits for relperm/PVT
TABDIMS
2 1 4 3 1 /

-- Unified output files
UNIFOUT

-- Simulation start date
START
1 JAN 2007 /
/

```

---
## ECLIPSE - GRID
* ECLIPSE does not use grid cell dimensions and properties for the calculation of fluid flows.
* Instead, the cell pore volume and transmissibility are used.
* The main purpose of the GRID Section is to provide ECLIPSE with the information necessary for the calculation of cell pore volume and transmissibility in all directions.

---
```PHP
GRID

-- Cell dimensions in X, Y, Z directions
DX
75*500 /
DY
75*500 /
DZ
75*50 /

-- Top depths of first layer (TVDSS)
BOX
1 5 1 5 1 1 /
TOPS
25*8000 /
ENDBOX

```
---

```php

-- Permeability (md) in X, Y, Z directions
PERMX
25*200 25*1000 25*200 /
PERMY
25*150 25*800 25*150 /
PERMZ
25*20 25*100 25*20 /

-- Porosity (fraction)
PORO
75*0.20 /

-- Request INIT file with static properties
INIT

```

---
## ECLIPSE - PROPS
* This includes fluid PVT properties, rock compressibility and saturation functions.
* The data is needed to evaluate phase density at reservoir and stock tank conditions using the black oil equation.

![bg right height:4in](img6.png)

---
```php
PROPS

-- Fluid densities (lb/ft3): oil, water, gas
DENSITY
49 63 0.01 /

-- Dead oil PVT: P, Bo, viscosity
PVDO
300 1.25 1.0
800 1.20 1.1
6000 1.15 2.0 /

-- Water PVT: P, Bw, Cw, viscosity, viscosibility
PVTW
4500 1.02 3.0E-06 0.8 0.0 /

-- Rock compressibility: Pref, Cr
ROCK
4500 4e-06 /

```
---
```php
-- Oil-water relperm and Pc tables
-- First table: 1000 mD rock
SWOF
0.15 0.0 0.9 4.0
0.45 0.2 0.3 0.8
0.68 0.4 0.1 0.2
0.8  0.55 0.0 0.1 /
-- Second table: 200 mD rock
0.25 0.0 0.9 9.0
0.5  0.2 0.3 1.0
0.7  0.4 0.1 0.45
0.8  0.55 0.0 0.22 /
/

```
---
## ECLIPSE - SOLUTION
* The SOLUTION section is used to define the initial conditions of the simulation.
* These include: initial pressure and phase saturation for each grid cell, initial solution ratios, that is gas-oil and/or oil-gas ratio for each cell, depth dependence of reservoir fluid properties, which are API, saturated GOR, bubble point, saturated OGR and dew point versus depth, initial analytical aquifer conditions, etc

---
```php
REGIONS

-- Assign saturation region numbers
SATNUM
25*2 25*1 25*2 /
/

SOLUTION
-- Initial equilibration: datum depth, pressure, WOC, Pc@WOC
EQUIL
8075 4500 8500 0 /

-- Restart output at t=0
RPTRST
BASIC=2 /
/
```
---
## ECLIPSE - SUMMARY
* The SUMMARY section is used only to request output of certain simulation results. 

```php
SUMMARY

-- Report field average pressure
FPR
-- Report well BHP
WBHP
/
-- Report field production rates and totals
FOPR
FWPR
FOPT
FWPT
-- Report water cut in well PROD
WWCT
/
```
---
## ECLIPSE - SCHEDULE
* The SCHEDULE section is used to specify the means of production and injection for the entire model, advance the simulation and specify any other data that depends on time.

---
```php
SCHEDULE

-- Restart output after t>0
RPTRST
BASIC=2 /
/

-- Producer well definition: location and reference phase
WELSPECS
PROD GR1 1 1 1* OIL /
/

-- Completion intervals for producer: perforated layers 1–3
COMPDAT
PROD 1 1 1 3 OPEN 2 1* 0.667 5* /
/

-- Producer controls: liquid rate, max BHP
WCONPROD
PROD OPEN LRAT 1* 1* 1* 10000 1* 2000.0 /
/

```

---
```php
-- Injector well definition
WELSPECS
INJ GR2 5 5 1* WATER /
/

-- Completion intervals for injector: perforated layers 1–3
COMPDAT
INJ 5 5 1 3 OPEN 2 1* 0.667 5* /
/

-- Injector controls: water rate, max BHP
WCONINJ
INJ WATER OPEN RATE 11000 3* 10000 /
/

-- Timestep schedule: 10 steps of 200 days each
TSTEP
10*200 /
/

END
```
---
## Results - Initial Oil Saturation
![height:5.7in](grtframe.jpg)

---
## Results - Field Production Rates
![height:6.5in](FW.png)

---
## Results - Field Total Field Production
![height:6.5in](RT.png)

---
## Results - Well Bottom Hole Pressure
![height:6.5in](WH.png)
