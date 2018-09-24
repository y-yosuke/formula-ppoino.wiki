# fp024c - Side Mirror Comparison (Passive Flow Jet Control)

## Introduction

Ferrari introduced very interesting side mirrors for their 2018 F1 car. Toro Rosso and Red Bull followed it.

- https://www.formula1.com/en/latest/technical/2018/4/tech-tuesday--how-ferraris-f1-car-has-evolved-from-2017-to-2018.html
- https://www.autosport.com/f1/news/137239/toro-rosso-adds-ferraristyle-channelled-mirrors
- https://www.autosport.com/f1/news/138187/red-bull-reveals-ferraristyle-f1-mirrors

The design of the side mirror seems to use a passive flow jet control.

- https://scholarlyrepository.miami.edu/cgi/viewcontent.cgi?article=1506&context=oa_theses

A passive flow jet mirror and closed fairing mirrors are compared in CFD simulations to know their charactaristics.

---

## Models

### Model Car Overview

- Overall Length : 3980 [mm]
- Overall Width : 1800 [mm]
- Wheel Base : 2650 [mm]
- Road Legal Design
- GitHub: https://github.com/y-yosuke/formula-ppoino

![fp-024c_cfd-model_overview](https://user-images.githubusercontent.com/3119480/44393143-dac30680-a56e-11e8-8336-48f1843bfbf2.png)

### Side Mirror Models

![fp-024c_cfd-model_side-mirrors](https://user-images.githubusercontent.com/3119480/44392217-a51d1e00-a56c-11e8-8aae-03bbf1a8f7fe.gif)

<br>

#### Side Mirrorless

<img src="https://user-images.githubusercontent.com/3119480/44392216-a51d1e00-a56c-11e8-9740-5d5143e6d51d.png"  align="right" width="50%">

- No Mirror

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

#### Side Mirror Origin

<img src="https://user-images.githubusercontent.com/3119480/44392213-a4848780-a56c-11e8-8221-ee59fd6d1f78.png" align="right" width="50%">

- Closed Fairing

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

#### Side Mirror B

<img src="https://user-images.githubusercontent.com/3119480/44392209-a3ebf100-a56c-11e8-8d85-e413a028f218.png" align="right" width="50%">

- Passive Flow Jet
- Shape along Flow of "Side Mirrorless"
- Road Legal
  - Legal Size of Mirror Surface 
  - No edge with radius less than 2.5[mm]

<br>
<br>
<br>
<br>

#### Side Mirror C

<img src="https://user-images.githubusercontent.com/3119480/44392210-a4848780-a56c-11e8-870b-e07548bf5874.png" align="right" width="50%">

- Closed Fairing
- Shape of Side Mirror B extended forward
- Shape along Flow of "Side Mirrorless"
- Road Legal
  - Legal Size of Mirror Surface 
  - No edge with radius less than 2.5[mm]

<br>
<br>
<br>
<br>

---

## Simulations

SimScale Project: https://www.simscale.com/workbench/?pid=2112433938440842326#tab_0-0

### Conditions

- Freestream Velocity Magnitude Value : 30 [m/s]
- Ride Height : Front / Rear = 110 [mm] / 110 [mm]
- RF : Radiator Flow [m<sup>3</sup>/s]

### Results - Coefficients

#### Side Mirror-less			
												
Coef.	| Whole Car | Body & Mirror | Body | Mirror | Fr Wheel | Rr Wheel
---	| ---: | ---: | ---: | ---: | ---: | ---: 
Cd	|	0.5606	|	0.4481	|	0.4481	|	0.0000	|	0.0495	|	0.0629
Cl	|	-0.1979	|	-0.2359	|	-0.2359	|	0.0000	|	0.0305	|	0.0074
Clf	|	-0.0761	|	-0.1202	|	-0.1202	|	0.0000	|	0.0365	|	0.0077
Clr	|	-0.1218	|	-0.1156	|	-0.1156	|	0.0000	|	-0.0059	|	-0.0003
CoP	|	0.6155	|	0.4902	|	0.4902	|		|	-0.1943	|	-0.0355
L/D	|	-0.3531	|	-0.5263	|	-0.5263	|		|	0.6163	|	0.1180
RF	|	0.1616	|	m<sup>3</sup>/s	|		|		|		|	

#### Side Mirror - Origin
												
Coef.	| Whole Car | Body & Mirror | Body | Mirror | Fr Wheel | Rr Wheel
---	| ---: | ---: | ---: | ---: | ---: | ---:
Cd	|	0.5630	|	0.4521	|	0.4442	|	0.0078	|	0.0490	|	0.0619
Cl	|	-0.1759	|	-0.2126	|	-0.2273	|	0.0147	|	0.0302	|	0.0065
Clf	|	-0.0546	|	-0.0983	|	-0.1103	|	0.0120	|	0.0361	|	0.0076
Clr	|	-0.1213	|	-0.1143	|	-0.1170	|	0.0027	|	-0.0059	|	-0.0011
CoP	|	0.6894	|	0.5377	|	0.5147	|	0.1822	|	-0.1944	|	-0.1649
L/D	|	-0.3124	|	-0.4703	|	-0.5117	|	1.8818	|	0.6164	|	0.1050
RF	|	0.1619	|	m<sup>3</sup>/s	|		|		|		|	

#### Side Mirror - B

Coef.	| Whole Car | Body & Mirror | Body | Mirror | Fr Wheel | Rr Wheel
---	| ---: | ---: | ---: | ---: | ---: | ---:
Cd	|	0.5655	|	0.4534	|	0.4459	|	0.0075	|	0.0494	|	0.0628
Cl	|	-0.1953	|	-0.2324	|	-0.2345	|	0.0020	|	0.0303	|	0.0068
Clf	|	-0.0693	|	-0.1132	|	-0.1166	|	0.0035	|	0.0362	|	0.0077
Clr	|	-0.1260	|	-0.1192	|	-0.1178	|	-0.0014	|	-0.0059	|	-0.0009
CoP	|	0.6453	|	0.5131	|	0.5025	|	-0.6959	|	-0.1951	|	-0.1247
L/D	|	-0.3453	|	-0.5126	|	-0.5258	|	0.2725	|	0.6139	|	0.1087
RF	|	0.1620	|	m<sup>3</sup>/s	|		|		|		|	

#### Side Mirror - C

Coef.	| Whole Car | Body & Mirror | Body | Mirror | Fr Wheel | Rr Wheel
---	| ---: | ---: | ---: | ---: | ---: | ---:
Cd	|	0.5653	|	0.4534	|	0.4448	|	0.0085	|	0.0492	|	0.0628
Cl	|	-0.1942	|	-0.2314	|	-0.2326	|	0.0012	|	0.0301	|	0.0071
Clf	|	-0.0680	|	-0.1117	|	-0.1150	|	0.0032	|	0.0360	|	0.0077
Clr	|	-0.1261	|	-0.1197	|	-0.1177	|	-0.0020	|	-0.0059	|	-0.0006
CoP	|	0.6496	|	0.5171	|	0.5058	|	-1.6393	|	-0.1956	|	-0.0783
L/D	|	-0.3435	|	-0.5104	|	-0.5230	|	0.1429	|	0.6127	|	0.1133
RF	|	0.1622	|	m<sup>3</sup>/s	|		|		|		|	

---

## Comparisons

### Coefficients and Radiator Flow Comparison

Coef.	| Mirrorless | Side Mirror Origin | Side Mirror B | Side Mirror C
---	| ---: | ---: | ---: | ---:
Cd	|	0.5606	|	0.5630	|	0.5655	|	0.5653
Cl	|	-0.1979	|	-0.1759	|	-0.1953	|	-0.1942
Clf	|	-0.0761	|	-0.0546	|	-0.0693	|	-0.0680
Clr	|	-0.1218	|	-0.1213	|	-0.1260	|	-0.1261
CoP	|	0.6155	|	0.6894	|	0.6453	|	0.6496
L/D	|	-0.3531	|	-0.3124	|	-0.3453	|	-0.3435
RF	|	0.1616	|	0.1619	|	0.1620	|	0.1622

Differences from Mirrorless

Coef.	| Mirrorless	| Side Mirror Origin | Side Mirror B | Side Mirror C
---	| ---: | ---: | ---: | ---:
Cd	|	0.0000	|	0.0024	|	0.0050	|	0.0047
Cl	|	0.0000	|	0.0220	|	0.0026	|	0.0037
Clf	|	0.0000	|	0.0215	|	0.0068	|	0.0081
Clr	|	0.0000	|	0.0005	|	-0.0042	|	-0.0043
CoP	|	0.0000	|	0.0739	|	0.0298	|	0.0341
L/D	|	0.0000	|	0.0406	|	0.0078	|	0.0096
RF	|	0.0000	|	0.0003	|	0.0004	|	0.0006

![fp024c_cfd_coef-comparison](https://user-images.githubusercontent.com/3119480/45804453-1c260d80-bcf7-11e8-9007-ec8b1120ccb1.png)

- Remarkable front downforce decrease (lift increase) of "Side Mirror Origin"

---

### Cd Comparison

Mirror Type	|	Whole Car	|	Body	|	Mirror	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:	|	---:
Mirrorless	|	0.5606	|	0.4481	|	0.0000	|	0.0495	|	0.0629
Side Mirror Origin	|	0.5630	|	0.4442	|	0.0078	|	0.0490	|	0.0619
Side Mirror B	|	0.5655	|	0.4459	|	0.0075	|	0.0494	|	0.0628
Side Mirror C	|	0.5653	|	0.4448	|	0.0085	|	0.0492	|	0.0628

Differences from Mirrorless

Mirror Type	|	Whole Car	|	Body	|	Mirror	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:	|	---:
Mirrorless	|	0.0000	|	0.0000	|	0.0000	|	0.0000	|	0.0000
Side Mirror Origin	|	0.0024	|	-0.0039	|	0.0078	|	-0.0005	|	-0.0010
Side Mirror B	|	0.0050	|	-0.0023	|	0.0075	|	-0.0002	|	-0.0001
Side Mirror C	|	0.0047	|	-0.0033	|	0.0085	|	-0.0003	|	-0.0002

![fp024c_cfd_cd-comparison](https://user-images.githubusercontent.com/3119480/45804451-1c260d80-bcf7-11e8-8ce4-0fa5c4a1b730.png)

- The drags of only the mirrors are almost similar.
  - Although the differences are small, "Side Mirror B" has the smallest drag.
- The differences of the body drag reductions by the mirrors are larger than the differences of the drags of the only mirrors.
  - "Side Mirror Origin" has the largest reduction in body drag.

---

### Cl Comparison

Mirror Type	|	Whole Car	|	Body	|	Mirror	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:	|	---:
Mirrorless	|	-0.1979	|	-0.2359	|	0.0000	|	0.0305	|	0.0074
Side Mirror Origin	|	-0.1759	|	-0.2273	|	0.0147	|	0.0302	|	0.0065
Side Mirror B	|	-0.1953	|	-0.2345	|	0.0020	|	0.0303	|	0.0068
Side Mirror C	|	-0.1942	|	-0.2326	|	0.0012	|	0.0301	|	0.0071

Differences from Mirrorless

Mirror Type	|	Whole Car	|	Body	|	Mirror	|	Fr Wheel	|	Rr Wheel
---	|	---:	|	---:	|	---:	|	---:	|	---:
Mirrorless	|	0.0000	|	0.0000	|	0.0000	|	0.0000	|	0.0000
Side Mirror Origin	|	0.0220	|	0.0085	|	0.0147	|	-0.0003	|	-0.0009
Side Mirror B	|	0.0026	|	0.0014	|	0.0020	|	-0.0002	|	-0.0006
Side Mirror C	|	0.0037	|	0.0032	|	0.0012	|	-0.0004	|	-0.0003

![fp024c_cfd_cl-comparison](https://user-images.githubusercontent.com/3119480/45804452-1c260d80-bcf7-11e8-8c4f-6384fd2c42d0.png)

- Side Mirror B and C decrease the amount of downforce reduction compared with Side Mirror Origin.
  - The shape of the mirror along the flow seems important for the downforce.

---

### Streamline Comparison

#### Streamlines around the mirrors (GIF Animation)

![fp024c_cfd_side-mirrors_ym650-streamlines](https://user-images.githubusercontent.com/3119480/44390378-1a3a2480-a568-11e8-9dda-97d217eaad8c.gif)

#### Side Mirrorless

<img src="https://user-images.githubusercontent.com/3119480/44390377-1a3a2480-a568-11e8-9797-da082a9dcad5.png" width="60%" align="right" style="margin-left: 15px;">

- Around 15-20 [deg] upward flow in the area for side mirrors

<br>
<br>
<br>
<br>
<br>
<br>

#### Side Mirror Origin

<img src="https://user-images.githubusercontent.com/3119480/44390376-1a3a2480-a568-11e8-9bfd-cc60e7e07b8e.png" width="60%" align="right" style="margin-left: 15px;">

- The flow above the mirror is bent downward.
  - This seems one cause of lift force generation.

<br>
<br>
<br>
<br>

#### Side Mirror B

<img src="https://user-images.githubusercontent.com/3119480/44390374-19a18e00-a568-11e8-8b40-a5a68ccdfd39.png" width="60%" align="right" style="margin-left: 15px;">

- The changes in flow seem smallest and smooth.

<br>
<br>
<br>
<br>
<br>
<br>
<br>

#### Side Mirror C

<img src="https://user-images.githubusercontent.com/3119480/44390375-19a18e00-a568-11e8-8452-a8f98fe1a4cd.png" width="60%" align="right" style="margin-left: 15px;">

- The flow resembles that of "side mirror B".
- Some of the flow passing below the mirror is bent upward.

<br>
<br>
<br>
<br>
<br>

### Comparison of Side Mirrors B and C - Detailed Streamlines

![fp024c_cfd_streamlines_side-mirror-b-c_ym650_zoomin-more_b](https://user-images.githubusercontent.com/3119480/45925699-9bb11800-bf55-11e8-9508-b8449325569e.gif)


#### Side Mirror B

<img src="https://user-images.githubusercontent.com/3119480/45925698-9b188180-bf55-11e8-9cfe-577d6a6ac8aa.png" width="60%" align="right" style="margin-left: 15px;">

- Jet flows are generated between the outer and inner fairings.
- The upper jet flow seems not enough.

<br>
<br>
<br>
<br>
<br>
<br>

#### Side Mirror C

<img src="https://user-images.githubusercontent.com/3119480/45925700-9bb11800-bf55-11e8-991e-087b1efe100a.png" width="60%" align="right" style="margin-left: 15px;">

- The confluence point seems closer to the mirror than Side Mirror B.

<br>
<br>
<br>
<br>
<br>
<br>
<br>



---

## Summary

- Drags
  - Compared with only the mirrors, the drag of the Side Mirror B using "Passive Flow Jet Control" aimed at reducing drag is the smallest. However, the differences are small.
  - The differences of the body drags due to the mirrors are larger than the differences of the drags of the mirrors only.
  - It is necessary to evaluate the drag on the whole car.
- Downforce
  - The front downforce decrease (lift increase) of "Side Mirror Origin" is remarkablly large.
  - Side Mirror B and C decrease the amount of downforce reduction compared with Side Mirror Origin.
  - The shape of the mirror along the flow seems important for the downforce.
