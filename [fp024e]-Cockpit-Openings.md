# fp024e - Cockpit Openings

## Introduction

Formula cars generally have a cockpit opening.
However, it is not difficult to imagine that the opening will be an aerodynamic disadvantage.

In this study, CFD calculations are performed on several types of formula-style car cockpit openings to examine their effects.

---

## Models

### Model Car Overview

- Overall Length : 3980 [mm]
- Overall Width : 1800 [mm]
- Wheel Base : 2650 [mm]
- Road Legal Design
- GitHub: https://github.com/y-yosuke/formula-ppoino

![fp024e_cfd_whole-car](https://user-images.githubusercontent.com/3119480/62784916-7a6c0280-bafa-11e9-8c04-1a864571c1c3.jpg)

### Cockpit Opening Models

![fp024c_cfd_cockpit-openings](https://user-images.githubusercontent.com/3119480/62784881-6c1de680-bafa-11e9-8b16-7f7693038d79.gif)

#### The Original Cockpit Opening

- for the control data
- Opening Area at Z610mm : 0.348 [m<sup>2</sup>]
- ![fp024e_cfd_original-cockpit](https://user-images.githubusercontent.com/3119480/62784913-7a6c0280-bafa-11e9-90aa-46b947747756.png)

#### Helmet on Racing Position

- Opening Area at Z610mm : 0.324 [m<sup>2</sup>]
- ![fp024e_cfd_helmet-on-racing-position](https://user-images.githubusercontent.com/3119480/62784915-7a6c0280-bafa-11e9-9e6e-cedd7fe4276b.png)

#### Cockpit Center Bridge

- Opening Area at Z610mm : 0.313 [m<sup>2</sup>]
- ![fp024e_cfd_center-bridge](https://user-images.githubusercontent.com/3119480/62784912-7a6c0280-bafa-11e9-91b1-b97f4906ce35.png)

#### Cockpit Center Bridge with Helmet

- Opening Area at Z610mm : 0.289 [m<sup>2</sup>]
- ![fp024e_cfd_center-bridge-with-helmet](https://user-images.githubusercontent.com/3119480/62784911-79d36c00-bafa-11e9-9902-0c5be2a72ffa.png)

#### 25mm Thicker Headrest

- Opening Area at Z610mm : 0.262 [m<sup>2</sup>]
- ![fp024e_cfd_25mm-thicker-headrest](https://user-images.githubusercontent.com/3119480/62785249-3f1e0380-bafb-11e9-8b2b-162352a60602.png)

#### Passenger Seat Fairing

- Opening Area at Z610mm : 0.000 [m<sup>2</sup>]
- ![fp024e_cfd_passenger-seat-fairing](https://user-images.githubusercontent.com/3119480/62784917-7b049900-bafa-11e9-9285-35674e312f97.png)

- However, because the CFD calculation model is mirrored at the center plane for reducing nodes, it is equivalent to the model with the driver and passenger seats both covered with fairings.
    - ![fp024e_cfd_passenger-seat-fairing_calculation-model](https://user-images.githubusercontent.com/3119480/62784909-79d36c00-bafa-11e9-9d59-cb93a0786adc.png)

---

## Simulations

SimScale Project URL: https://www.simscale.com/workbench/?pid=4976467516240040687&mi=spec%3A556bf652-d7dd-4ccb-9f29-daede015a919%2Cservice%3ASIMULATION%2Cstrategy%3A98

### Conditions

Conditions
Freestream Velocity Magnitude Value : 30 [m/s]
Ride Height : Front / Rear = 110 [mm] / 110 [mm]

### Results - Coefficieints

#### The Original Cockpit Opening

Coef.	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---:	|	---:	|	---:	|	---:	|	---:
Cm	|	0.0274	|	0.0022	|	0.0211	|	0.0041
Cd	|	0.5679	|	0.4567	|	0.0490	|	0.0622
Cl	|	-0.1922	|	-0.2298	|	0.0305	|	0.0071
Clf	|	-0.0687	|	-0.1127	|	0.0364	|	0.0076
Clr	|	-0.1235	|	-0.1171	|	-0.0059	|	-0.0006
CoP	|	0.6426	|	0.5095	|	-0.1925	|	-0.0791
L/D	|	-0.3384	|	-0.5031	|	0.6225	|	0.1134

#### Helmet on Racing Position

Coef.	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---:	|	---:	|	---:	|	---:	|	---:
Cm	|	0.0290	|	0.0036	|	0.0213	|	0.0041
Cd	|	0.5629	|	0.4504	|	0.0493	|	0.0632
Cl	|	-0.1949	|	-0.2328	|	0.0307	|	0.0072
Clf	|	-0.0684	|	-0.1128	|	0.0366	|	0.0077
Clr	|	-0.1265	|	-0.1200	|	-0.0059	|	-0.0005
CoP	|	0.6488	|	0.5155	|	-0.1920	|	-0.0740
L/D	|	-0.3463	|	-0.5169	|	0.6239	|	0.1137

#### Cockpit Center Bridge

Coef.	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---:	|	---:	|	---:	|	---:	|	---:
Cm	|	0.0319	|	0.0067	|	0.0211	|	0.0041
Cd	|	0.5638	|	0.4521	|	0.0491	|	0.0626
Cl	|	-0.1948	|	-0.2322	|	0.0304	|	0.0071
Clf	|	-0.0654	|	-0.1094	|	0.0363	|	0.0077
Clr	|	-0.1293	|	-0.1228	|	-0.0059	|	-0.0006
CoP	|	0.6640	|	0.5290	|	-0.1938	|	-0.0844
L/D	|	-0.3454	|	-0.5136	|	0.6181	|	0.1128

#### Cockpit Center Bridge with Helmet

Coef.	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---:	|	---:	|	---:	|	---:	|	---:
Cm	|	0.0320	|	0.0069	|	0.0211	|	0.0040
Cd	|	0.5618	|	0.4496	|	0.0492	|	0.0630
Cl	|	-0.2008	|	-0.2385	|	0.0304	|	0.0073
Clf	|	-0.0684	|	-0.1124	|	0.0363	|	0.0077
Clr	|	-0.1324	|	-0.1261	|	-0.0059	|	-0.0004
CoP	|	0.6594	|	0.5287	|	-0.1937	|	-0.0520
L/D	|	-0.3574	|	-0.5306	|	0.6186	|	0.1161

#### 25mm Thicker Headrest

Coef.	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---:	|	---:	|	---:	|	---:	|	---:
Cm	|	0.0333	|	0.0082	|	0.0211	|	0.0041
Cd	|	0.5618	|	0.4498	|	0.0491	|	0.0628
Cl	|	-0.1999	|	-0.2375	|	0.0304	|	0.0072
Clf	|	-0.0666	|	-0.1105	|	0.0363	|	0.0077
Clr	|	-0.1333	|	-0.1269	|	-0.0059	|	-0.0004
CoP	|	0.6667	|	0.5345	|	-0.1938	|	-0.0604
L/D	|	-0.3558	|	-0.5280	|	0.6183	|	0.1152

#### Passenger Seat Fairing

Coef.	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---:	|	---:	|	---:	|	---:	|	---:
Cm	|	0.0489	|	0.0237	|	0.0216	|	0.0036
Cd	|	0.5535	|	0.4419	|	0.0492	|	0.0625
Cl	|	-0.2102	|	-0.2495	|	0.0313	|	0.0080
Clf	|	-0.0562	|	-0.1010	|	0.0372	|	0.0076
Clr	|	-0.1540	|	-0.1485	|	-0.0059	|	0.0003
CoP	|	0.7328	|	0.5951	|	-0.1880	|	0.0426
L/D	|	-0.3797	|	-0.5646	|	0.6373	|	0.1277


## Comparisons

### Comparison of Coefficients

Comparison of the Whole Body Coefficients

Coef.	|	Original<br> Cockpit Opening	|	Helmet on<br> Racing Position	|	Center Bridge	|	Center<br> Bridge & Helmet	|	25mm Thicker<br> Head Rest	|	Passenger<br> Seat Fairing
---	|	---:	|	---:	|	---:	|	---:	|	---:	|	---:
Cd	|	0.5679	|	0.5629	|	0.5638	|	0.5618	|	0.5618	|	0.5535
Cl	|	-0.1922	|	-0.1949	|	-0.1948	|	-0.2008	|	-0.1999	|	-0.2102
Clf	|	-0.0687	|	-0.0684	|	-0.0654	|	-0.0684	|	-0.0666	|	-0.0562
Clr	|	-0.1235	|	-0.1265	|	-0.1293	|	-0.1324	|	-0.1333	|	-0.1540
CoP	|	0.6426	|	0.6488	|	0.6640	|	0.6594	|	0.6667	|	0.7328
L/D	|	-0.3384	|	-0.3463	|	-0.3454	|	-0.3574	|	-0.3558	|	-0.3797

Differences from "Original Cockpit Opening"

Coef.	|	Original<br> Cockpit Opening	|	Helmet on<br> Racing Position	|	Center Bridge	|	Center<br> Bridge & Helmet	|	25mm Thicker<br> Head Rest	|	Passenger<br> Seat Fairing
---	|	---:	|	---:	|	---:	|	---:	|	---:	|	---:
∆Cd	|	0.0000	|	-0.0050	|	-0.0041	|	-0.0061	|	-0.0062	|	-0.0144
∆Cl	|	0.0000	|	-0.0027	|	-0.0026	|	-0.0086	|	-0.0076	|	-0.0180
∆Clf	|	0.0000	|	0.0003	|	0.0033	|	0.0003	|	0.0021	|	0.0126
∆Clr	|	0.0000	|	-0.0030	|	-0.0058	|	-0.0089	|	-0.0097	|	-0.0305
∆CoP	|	0.0000	|	0.0063	|	0.0214	|	0.0168	|	0.0242	|	0.0903
∆L/D	|	0.0000	|	-0.0078	|	-0.0070	|	-0.0189	|	-0.0173	|	-0.0413

![fp024e_cfd_coef-differences](https://user-images.githubusercontent.com/3119480/62006834-0d16b400-b181-11e9-8267-b99ba6c62440.png)

### Cd Comparison

Cockpit Opening	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:
Original Cockpit Opening	|	0.5679	|	0.4567	|	0.0490	|	0.0622
Helmet	|	0.5629	|	0.4504	|	0.0493	|	0.0632
Center Bridge	|	0.5638	|	0.4521	|	0.0491	|	0.0626
Center Bridge & Helmet	|	0.5618	|	0.4496	|	0.0492	|	0.0630
25mm Thicker Head Rest	|	0.5618	|	0.4498	|	0.0491	|	0.0628
Passenger Seat Fairing	|	0.5535	|	0.4419	|	0.0492	|	0.0625

Cd Differences from "Original Cockpit Opening"

Cockpit Opening	|	Whole Car	|	Body	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:
Original Cockpit Opening	|	0.0000	|	0.0000	|	0.0000	|	0.0000
Helmet	|	-0.0050	|	-0.0063	|	0.0002	|	0.0010
Center Bridge	|	-0.0041	|	-0.0046	|	0.0001	|	0.0004
Center Bridge & Helmet	|	-0.0061	|	-0.0071	|	0.0002	|	0.0008
25mm Thicker Head Rest	|	-0.0062	|	-0.0069	|	0.0001	|	0.0006
Passenger Seat Fairing	|	-0.0144	|	-0.0148	|	0.0002	|	0.0002

![fp024e_cfd_cd-differences](https://user-images.githubusercontent.com/3119480/62006832-0d16b400-b181-11e9-882a-608ac63d9852.png)

### Cl Comparison

Cockpit Opening	|	Whole Car	|	Clf	|	Clr	|	Body	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:	|	---:	|	---:
Original Cockpit Opening	|	-0.1922	|	-0.0687	|	-0.1235	|	-0.2298	|	0.0305	|	0.0071
Helmet	|	-0.1949	|	-0.0684	|	-0.1265	|	-0.2328	|	0.0307	|	0.0072
Center Bridge	|	-0.1948	|	-0.0654	|	-0.1293	|	-0.2322	|	0.0304	|	0.0071
Center Bridge & Helmet	|	-0.2008	|	-0.0684	|	-0.1324	|	-0.2385	|	0.0304	|	0.0073
25mm Thicker Head Rest	|	-0.1999	|	-0.0666	|	-0.1333	|	-0.2375	|	0.0304	|	0.0072
Passenger Seat Fairing	|	-0.2102	|	-0.0562	|	-0.1540	|	-0.2495	|	0.0313	|	0.0080

Cl Differences from "Original Cockpit Opening"

Cockpit Opening	|	Whole Car	|	Clf	|	Clr	|	Body	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:	|	---:	|	---:
Original Cockpit Opening	|	0.0000	|	0.0000	|	0.0000	|	0.0000	|	0.0000	|	0.0000
Helmet	|	-0.0027	|	0.0003	|	-0.0030	|	-0.0031	|	0.0002	|	0.0001
Center Bridge	|	-0.0026	|	0.0033	|	-0.0058	|	-0.0024	|	-0.0001	|	0.0000
Center Bridge & Helmet	|	-0.0086	|	0.0003	|	-0.0089	|	-0.0088	|	-0.0001	|	0.0003
25mm Thicker Head Rest	|	-0.0076	|	0.0021	|	-0.0097	|	-0.0077	|	-0.0001	|	0.0002
Passenger Seat Fairing	|	-0.0180	|	0.0126	|	-0.0305	|	-0.0197	|	0.0008	|	0.0009

![fp024e_cfd_cl-differences](https://user-images.githubusercontent.com/3119480/62006833-0d16b400-b181-11e9-9e63-f726acd04000.png)

### Cockpit Opening Area and Coefficients

 Case | Half of<br> Cockpit<br> Open<br> Area m<sup>2</sup> | Cd | Cl | Clf | Clr | CoP | L/D
--- | ---: | ---: | ---: | ---: | ---: | ---: | ---:
Original Cockpit Opening | 0.3479 | 0.5679 | -0.1922 | -0.0687 | -0.1235 | 0.6426 | -0.3384
Helmet | 0.3237 | 0.5629 | -0.1949 | -0.0684 | -0.1265 | 0.6488 | -0.3463
Center Bridge | 0.3129 | 0.5638 | -0.1948 | -0.0654 | -0.1293 | 0.664 | -0.3454
Center Bridge & Helmet | 0.2887 | 0.5618 | -0.2008 | -0.0684 | -0.1324 | 0.6594 | -0.3574
25mm Thicker Head Rest |0.2620 | 0.5618 | -0.1999 | -0.0666 | -0.1333 | 0.6667 | -0.3558
Passenger Seat Fairing| 0.0000 | 0.5535 | -0.2102 | -0.0562 | -0.1540 | 0.7328 | -0.3797

![fp024e_cfd_graph_open-area-coef](https://user-images.githubusercontent.com/3119480/65774153-ac9ff500-e178-11e9-9e8f-f6dc5c96ef50.png)

The overall trend seems as below.

- The smaller opening area
    - Decreasing the drag
    - Decreasing the front down force
    - Increasing the rear downforce

The graphs other than the case of  passenger seat fairing are expanded as below.

![fp024e_cfd_graph_open-area-coef_2](https://user-images.githubusercontent.com/3119480/65774152-ac9ff500-e178-11e9-8717-b8deca078bc5.png)

### Pressure Comparison

![fp024e_cfd_p-g_cokpit-openings](https://user-images.githubusercontent.com/3119480/65774164-ae69b880-e178-11e9-8f36-1c8b5f703bc5.gif)

Each Still Images

![fp024e_cfd_p-1_original-cockpit-opening](https://user-images.githubusercontent.com/3119480/65774172-af024f00-e178-11e9-8a5d-2d716a128793.png)

![fp024e_cfd_p-2_helmet-on-racing-position](https://user-images.githubusercontent.com/3119480/65774171-af024f00-e178-11e9-8c13-099cfa414598.png)

![fp024e_cfd_p-3_cockpit-center-bridge](https://user-images.githubusercontent.com/3119480/65774168-ae69b880-e178-11e9-8e37-0247393e2c93.png)

![fp024e_cfd_p-4_cockpit-center-bridge-with-helmet](https://user-images.githubusercontent.com/3119480/65774166-ae69b880-e178-11e9-87e1-3a3202aa8e33.png)

![fp024e_cfd_p-5_25mm-thicker-headrest](https://user-images.githubusercontent.com/3119480/65774176-af024f00-e178-11e9-8a04-41c62bb83792.png)

![fp024e_cfd_p-6_passenger-seat-fairing](https://user-images.githubusercontent.com/3119480/65774174-af024f00-e178-11e9-892e-9426ad3096fd.png)

The high pressure in front of the windshield at the front of the cockpit opening and in the front of the headrest at the rear of the cockpit seems to increase the front downforce.

### U Magnitude and Streamline Comparison

![fp024e_cfd_u-st-g_cokpit-openings](https://user-images.githubusercontent.com/3119480/65774154-ad388b80-e178-11e9-942e-b64715431f6a.gif)

Each Still Images

![fp024e_cfd_u-st-1_original-cockpit-opening](https://user-images.githubusercontent.com/3119480/65774158-add12200-e178-11e9-8ba8-16282ce6cd00.png)

![fp024e_cfd_u-st-2_helmet-on-racing-position](https://user-images.githubusercontent.com/3119480/65774156-add12200-e178-11e9-908d-d070bd4d7d84.png)

![fp024e_cfd_u-st-3_cockpit-center-bridge](https://user-images.githubusercontent.com/3119480/65774155-ad388b80-e178-11e9-83a5-22740dbe321c.png)

![fp024e_cfd_u-st-4_cockpit-center-bridge-with-helmet](https://user-images.githubusercontent.com/3119480/65774160-add12200-e178-11e9-9148-e79e3736c02a.png)

![fp024e_cfd_u-st-5_25mm-thicker-headrest](https://user-images.githubusercontent.com/3119480/65774162-ae69b880-e178-11e9-93b0-04ceccedfd1b.png)

![fp024e_cfd_u-st-6_passenger-seat-fairing](https://user-images.githubusercontent.com/3119480/65774157-add12200-e178-11e9-8fc4-cc99cb6045a7.png)

The flow disturbed by the cockpit opening is smaller, 
the flow around the rear wing is faster and increases the rear downforce..

---

## Summary

- The smaller opening area
    - Decreasing the drag
    - Decreasing the front downforce
    - Increasing the rear downforce
- The high pressure in front of the windshield at the front of the cockpit opening and in the front of the headrest at the rear of the cockpit seems to increase the front downforce.
- The flow disturbed by the cockpit opening is smaller, 
the flow around the rear wing is faster and increases the rear downforce..
