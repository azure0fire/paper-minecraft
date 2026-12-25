[한국어](../국문/마인크래프트%20불의%20확산%20특성과%20임계%20밀도.md) · [日本語](../일문/マインクラフトにおける火の延焼特性と臨界密度.md) · [PDF](Fire%20Spread%20and%20Critical%20Density%20in%20Minecraft.pdf)

# Fire Spread and Critical Density in Minecraft

<p align="center">Repeated In-Game Measurements Compared with Percolation Theory and Real Combustion</p>

<p align="right">Aiden Azure</p>

<a name="abs"></a>

## Abstract

Fire in Minecraft spreads by local probabilistic rules that involve no temperature, oxygen, or heat flux. This study measured that fire in more than 30,000 repeated trials on an unmodified Java Edition 1.21.1 server and compared the results with percolation theory and with the heat content of real fuels. Fire crossed gaps of up to two empty blocks sideways or downward and five blocks upward; no crossing occurred in 8,640 trials beyond these limits. In 32 × 32 forests of oak log columns five blocks tall, the critical density, defined as the tree density at which fire crosses the forest with a probability of one half, was 0.254 (95% CI 0.250–0.258). This value lies between a geometric lower bound of 0.115, computed for the 36 neighbors within reach of fire, and the four-neighbor percolation threshold of 0.592.

The critical density decreased with tree height and increased with the rate at which the material was consumed, reaching 0.549 for planks. Forests of leaves or wool showed no critical density: fire almost always died out before crossing, even when every cell was filled. Furnace fuel values did not follow real heat content, and the log-to-lava ratio differed from the real one by a factor of about 134 (88–185 depending on assumptions). Logs burned completely in sealed rooms containing enough oxygen for only about 1% of a log, and animals beside lava took no damage. These results indicate that Minecraft reproduces the competition between spread and burnout that governs the size of a fire, but not the amount of energy released or the transfer of heat through space.

Keywords: Minecraft, fire spread, percolation, critical density, heat of combustion, lava

## Contents

- [1. Introduction](#c1)
  - [1.1 Motivation](#c11)
  - [1.2 Research questions](#c12)
  - [1.3 Scope](#c13)
- [2. Background and Related Work](#c2)
  - [2.1 Flame spread over solid fuels](#c21)
  - [2.2 Percolation theory and forest-fire models](#c22)
  - [2.3 Heat content of wood, coal, and lava](#c23)
  - [2.4 Related work](#c24)
- [3. Methods](#c3)
  - [3.1 Rules of the fire block](#c31)
  - [3.2 Experimental environment](#c32)
  - [3.3 Experimental design](#c33)
  - [3.4 Statistical analysis](#c34)
  - [3.5 Energy calculations](#c35)
- [4. Range and Direction of Fire Spread](#c4)
  - [4.1 Maximum jump distance](#c41)
  - [4.2 Firebreak width](#c42)
  - [4.3 Directional spread on walls](#c43)
  - [4.4 Survivorship bias in arrival times](#c44)
  - [4.5 Comparison with real flame spread](#c45)
- [5. Critical Density of Log Forests](#c5)
  - [5.1 Density and crossing probability](#c51)
  - [5.2 Effect of forest size](#c52)
  - [5.3 Neighborhood and geometric lower bound](#c53)
  - [5.4 Effect of tree height](#c54)
  - [5.5 Effect of difficulty](#c55)
- [6. Effect of Material on Forest Fires](#c6)
  - [6.1 Comparison of four materials](#c61)
  - [6.2 Ratio of spread to consumption](#c62)
- [7. Energy Content of Fuels](#c7)
  - [7.1 Furnace fuel efficiency](#c71)
  - [7.2 Energy content of real materials](#c72)
  - [7.3 Direct comparison of logs and lava](#c73)
- [8. Omitted Physics](#c8)
  - [8.1 Oxygen](#c81)
  - [8.2 Fuel consumption](#c82)
  - [8.3 Radiant heat from lava](#c83)
  - [8.4 Common features of the omissions](#c84)
- [9. Discussion](#c9)
  - [9.1 Consistency of rules, theory, and measurement](#c91)
  - [9.2 Sensitivity of the energy comparison](#c92)
  - [9.3 Alternative explanations](#c93)
  - [9.4 Limitations](#c94)
  - [9.5 Strength of evidence](#c95)
- [10. Conclusion](#c10)
- [References](#ref)

<a name="c1"></a>

## 1. Introduction

<a name="c11"></a>

### 1.1 Motivation

Anyone who has built a wooden house in Minecraft has a story about fire. A stray flame can empty a hillside, or it can nibble at two trees and quit. Nothing in the game's picture of the world explains the difference, because the game has no picture of heat at all. A fire block rolls dice at intervals. Some rolls erase a neighboring block, others place a new flame nearby, and that is the whole of combustion.

Wildfire researchers will recognize the setup. Cellular automata and percolation models also reduce fire to local chances on a grid, and they are studied because small changes in those chances can separate a fire that dies from one that crosses the map. Minecraft differs in one useful respect: nobody designed its rules to answer a scientific question. They are simply there, in one of the most widely played games in the world, and they can be tested.

Testing is the point. Papers on the physics of fictional worlds usually have to guess at numbers the author never supplied. Here we can light the same fire three hundred times and write down what happens to the nearest tick.

<a name="c12"></a>

### 1.2 Research questions

We ask five things of this fire.

Research question 1. How far can it jump, and how do its speed and reliability depend on direction?

Research question 2. How dense must a forest be before fire crosses it, and does percolation theory predict that density?

Research question 3. How do tree height and building material move the threshold?

Research question 4. Do furnace fuels rank the way their real counterparts would by energy content?

Research question 5. Which requirements of real combustion does the game leave out?

<a name="c13"></a>

### 1.3 Scope

Everything below concerns Java Edition 1.21.1 [7]. Fire rules have changed between versions, so we make no claim about others, nor about Bedrock Edition or modded play. We also set aside rain, humid biomes, explosions, soul fire, and the separate rule that lets lava ignite its surroundings. A block is treated as a cube 1 m on a side.

Three kinds of statement need to be kept apart. Some come from reading the game's code, some from measurement, and some rest on physical values we had to assume. The text says which is which, and Section 9 grades the main claims accordingly.

<a name="c2"></a>

## 2. Background and Related Work

<a name="c21"></a>

### 2.1 Flame spread over solid fuels

A flame spreads over a solid by heating the fuel in front of it until that fuel gives off gas that can burn. Geometry matters, then. On a vertical wall the hot plume washes over the surface above the flame, which is why fire climbs so readily.

Climbing is not guaranteed, though. Saito et al. found that upward turbulent spread sustained itself on synthetic polymers but not on wood [11]; wood kept burning upward only when outside radiation passed a critical level [12]. Speed and survival are separate questions, and we will measure them separately.

Slopes act like a gentler version of a wall. In the equation form of McArthur's fire-danger meters, the rate of spread on a slope of θ degrees is R<sub>θ</sub> = R exp(0.069θ) [10], which doubles the rate about every 10°.

<a name="c22"></a>

### 2.2 Percolation theory and forest-fire models

Fill the cells of a grid at random with probability p and join neighbors that are both filled. Below a critical density p<sub>c</sub> the filled cells form islands; above it, one cluster runs from edge to edge. The threshold falls as neighbors reach farther. On a square grid it is about 0.592 with four neighbors, 0.407 with eight [5], and 0.165 when each cell connects to all 24 others in the surrounding 5 × 5 square [13].

Read "filled" as "tree" and "joined" as "can ignite," and percolation becomes a theory of forest fires. Grassberger, simulating a model in which trees grow and lightning strikes, conjectured that its critical state sits at the same density, 0.592… [2]. Such models usually take for granted that a tree touched by fire will burn. Minecraft makes no such promise, and much of what follows turns on that.

<a name="c23"></a>

### 2.3 Heat content of wood, coal, and lava

Forest Research puts the net calorific value of oven-dry wood at 19 GJ/t and that of house coal at 27–31 GJ/t [1]. Lava is a different kind of heat source. It does not burn; it only cools and freezes. For basaltic magma at 2,190 °F (1,200 °C), Lesher and Spera give a density of 2,600 kg/m³ and a specific heat of 1,450 J/(kg·K), and they list a heat of fusion of 396 kJ/kg for gabbro, its crystalline equivalent [4].

Burning also has a price in air. Most organic fuels release about 13.1 MJ per kilogram of oxygen consumed [3], so the energy in a fuel tells us how much oxygen it needs. Some buildings are protected by holding the air near 15% oxygen, although ignition is still possible at that level [9].

<a name="c24"></a>

### 2.4 Related work

The Minecraft Wiki documents where new flames can appear: within a 3 × 3 area, one block down to four blocks up, with odds that vary by height [6]. That is not the same as how far fire can jump between two objects, a distinction Section 4 makes precise. We searched for earlier work that measured fires in a game and set the results against percolation theory or fuel energy, and found none.

<a name="c3"></a>

## 3. Methods

<a name="c31"></a>

### 3.1 Rules of the fire block

We read the rules from the bytecode of version 1.21.1. A fire block carries an age from 0 to 15. It wakes every 30–39 ticks (34.5 on average, or about 1.7 s at 20 ticks per second), and each time there is a 1/3 chance that its age rises by 1. On waking it does two jobs. It tries to consume the six blocks it touches, and it tries to spread to empty cells nearby.

Two integers per material set the odds: a burn value b and an ignition value g. A touching block is consumed with the probability in Eq. (1), where N is 300 for blocks to the side and 250 for those above and below. An empty cell can catch fire only if it touches something flammable and lies within the 3 × 3 area, one block down to four up. Its chance per update is given by Eq. (2).

> P<sub>consume</sub> = b / N　　(1) Chance that a block is consumed

> P<sub>spread</sub> = (⌊(g + 40 + 7d) / (a + 30)⌋ + 1) / M　　(2) Chance that fire spreads to a cell

In Eq. (2), g is the highest ignition value touching the cell, a is the age of the fire, and d is the difficulty: 0 for Peaceful, 1 for Easy, 2 for Normal, 3 for Hard. The brackets ⌊ ⌋ drop the fraction, and a quotient of 0 means no spread. M is 100 for cells within one block of the fire's own height and grows to 200, 300, and 400 at two, three, and four blocks up. Odds shrink with height, but only upward does fire get to try at all beyond one block.

<b>Table 1. Ignition and burn values of the materials tested</b>

| Material | Ignition value g | Burn value b | Spread chance, new flame | Chance of consuming a side block | Mean life with one flame on a side |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Oak log | 5 | 5 | 2% | 1.7% | 103.5 s |
| Oak planks | 5 | 20 | 2% | 6.7% | 25.9 s |
| Oak leaves | 30 | 60 | 3% | 20.0% | 8.6 s |
| White wool | 30 | 60 | 3% | 20.0% | 8.6 s |
| Hay | 60 | 20 | 4% | 6.7% | 25.9 s |

<sub>Spread chance is per update at Normal difficulty, age 0, and a height difference of at most one block. Mean life is (300/b) × 34.5 ticks and assumes the flame does not go out.</sub>

Table 1 shows what these numbers do. Logs and planks ignite equally well, but planks burn away four times faster. Because Eq. (2) throws away fractions, ignition values from 5 to 30 end up as spread chances of 2% and 3%. The materials barely differ in how they catch fire. They differ enormously in how long they last.

Fire also has rules for dying. Without fuel beside it, a flame on solid ground disappears once its age passes 3. At age 15 it has a 1/4 chance of going out at each update if the block below cannot burn. Fire on netherrack is exempt from all of this. Nowhere in the fire block code did we find a check for oxygen, enclosure, or temperature.

<a name="c32"></a>

### 3.2 Experimental environment

Experiments ran on the official server software, unmodified, in an empty plains world with clear weather and Normal difficulty unless noted. Structures stood on stone, far enough apart that fire could not pass between them. Commands built each structure and lit it. Random ticks were off, which does not matter here because fire runs on scheduled ticks. We used the server's sprint function to run faster than real time; since every rule and every measurement is counted in ticks, the physics of the game is unchanged. When a run ended, we counted any flames still burning.

We also wrote our own simulation of the rules. It served only to check our reading of the code, and Section 9 compares the two. All fire results reported in Sections 4 to 8 come from the game.

<a name="c33"></a>

### 3.3 Experimental design

Table 2 lists the conditions. Gap and forest layouts were shuffled across the test area, and every forest received a fresh random arrangement of trees.

<b>Table 2. Experimental conditions and trials</b>

| No. | Experiment | Conditions | Trials per condition | Observation limit |
|:---:|:---:|:---:|:---:|:---:|
| 1 | Gaps | Planks, logs, wool, hay × 3 directions × 1–6 empty blocks | 160 (planks 480) | 24,000 ticks |
| 2 | Walls | Planks, logs, wool, leaves | 300 | 72,000 ticks |
| 3 | Forests (size) | Logs, H = 5, L = 24, 32, 48, 8–10 densities | 50, 100, 46 | 90,000 ticks |
| 3 | Forests (height) | Logs, L = 32, H = 1, 2, 3, 8, 8–9 densities | 50 | 90,000 ticks |
| 3 | Forests (material) | Planks, leaves, wool, L = 32, H = 5, 8 densities | 50 | 90,000 ticks |
| 3 | Forests (additional) | Leaves at 6 densities from 0.5 to 1.0; wool at 0.9 and 1.0 | 50 | 30,000 ticks |
| 1, 3 | Difficulty | Plank gaps and log forests (L = 32, H = 5) on Peaceful and Hard | 160, 50 | 24,000 / 90,000 ticks |
| 4 | Furnaces | 10 fuels | 10 | 30,000 ticks |
| 5 | Rooms | Sealed, open | 300 | 24,000 ticks |
| 5 | Netherrack and stone | 2 floor types | 100 | 30,000 ticks |
| 5 | Lava and cows | 0, 1, 3, 6 empty blocks, and inside lava | 10 | 30,000 ticks |

<sub>The observation limit is the longest a run was allowed to last. L is the side of the forest and H the height of the columns.</sub>

<b>Gaps.</b> We lit one of two facing 5 × 5 panels separated by 1–6 empty blocks. Losing even one block of the far panel counted as a crossing.

<b>Walls.</b> We lit the middle of a wall 21 blocks wide, 21 tall, and one thick, then noted when flames first appeared 4 and 8 blocks above, beside, and below. Checks came every 5 ticks.

<b>Forests.</b> Each cell of an L × L stone floor received a column of height H with probability p. We lit one whole edge and watched the opposite one, checking every 20 ticks, more often than any flame can update.

<b>Furnaces.</b> We loaded a known amount of fuel, supplied more raw iron than it could smelt, and counted ingots.

<b>Missing physics.</b> A single log burned in a stone room with a 3 × 3 × 3 interior, either sealed or with the ceiling open. In separate tests we left fires on netherrack and on stone for 30,000 ticks, and we stood cows at several distances from lava, with cows in the lava as a control.

<b>Photographs.</b> The measured runs took place on a server with no display, so no pictures of them exist. The photographs in this paper show scenes we rebuilt afterward in the same version of the game, with the same dimensions, materials, and ignition points. A small mod of our own moved the camera and saved the screen; it changed nothing else. None of the photographed fires enter the statistics. We burned several forests at density 0.36 and show one whose burned fraction was close to the measured average.

<a name="c34"></a>

### 3.4 Statistical analysis

Proportions carry 95% Wilson intervals. For forests we fitted the logistic curve of Eq. (3) to the outcomes and call p<sub>50</sub>, the density with an even chance of crossing, the critical density; its interval comes from the delta method. Burn times in the two kinds of room were compared with a Mann-Whitney test.

> P(p) = 1 / (1 + exp[−k(p − p<sub>50</sub>)])　　(3) Chance that fire crosses a forest

<a name="c35"></a>

### 3.5 Energy calculations

Four textbook relations cover the comparison with real materials: heat from burning a volume of fuel, Eq. (4); heat from cooling and freezing lava, Eq. (5); oxygen needed for complete combustion, Eq. (6); and radiant flux at a distance r from a small lava surface, Eq. (7).

> Q = ρVh　　(4) Heat from burning fuel

> Q<sub>lava</sub> = ρV(c̄ΔT + L<sub>f</sub>)　　(5) Heat from cooling lava

> m<sub>O₂</sub> = Q / (13.1 MJ/kg)　　(6) Oxygen for complete combustion

> q = εσT⁴A / (πr²)　　(7) Radiant flux from lava

The inputs are in Table 3. Nine pieces of coal make a block, so one piece is 1/9 m³. We assumed a mean specific heat of 1,200 J/(kg·K) for lava as it cools all the way to room temperature, because the published 1,450 J/(kg·K) describes the melt and would overcount heat from the solid. The range 1,000–1,450 J/(kg·K) is tested in Section 9.

<b>Table 3. Inputs to the energy calculations</b>

| Quantity | Value | Type | Basis |
|:---:|:---:|:---:|:---:|
| Bulk density of coal | 850 kg/m³ | Published | Forest Research[1] |
| Calorific value of coal | 29 GJ/t (27–31) | Published | Same source, middle of range |
| Solid density of coal | 1,350 kg/m³ | Assumed | For the sensitivity check; unverified |
| Density of oak | 500 kg/m³ (400–600) | Assumed | Chosen from the range for wood; unverified |
| Calorific value of wood | 19 GJ/t | Published | Oven-dry wood [1] |
| Density of lava | 2,600 kg/m³ | Published | Basaltic magma, 2,190 °F (1,200 °C) [4] |
| Mean specific heat of lava | 1,200 J/(kg·K) (1,000–1,450) | Assumed | Upper limit is the melt value [4] |
| Heat of fusion of lava | 396 kJ/kg (396–500) | Published | Gabbro and basaltic magma [4] |
| Cooling range of lava | 1,180 K | Assumed | From 1,200 °C to 20 °C |
| Heat released per kg of oxygen | 13.1 MJ | Published | Huggett[3] |
| Air density and oxygen mass fraction | 1.2 kg/m³, 0.233 | Assumed | Common values for dry air at room temperature |
| Emissivity of lava | 0.9 | Assumed | Unverified |

<a name="c4"></a>

## 4. Range and Direction of Fire Spread

<a name="c41"></a>

### 4.1 Maximum jump distance

Flames live in empty cells beside fuel, never inside the fuel itself. To cross a gap of n empty blocks, a flame in the cell next to one object must light the cell next to the other, a distance of n − 1. The rules allow a step of one block sideways or down and four blocks up. The longest jumps should therefore be 2, 2, and 5 blocks, one more than the wiki's spread range in each direction.

<b>Table 4. How often fire crossed a gap, by width and direction</b>

| Direction | Empty blocks | Logs | Hay | Planks | Wool |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Sideways | 1 | 100.0 (97.7–100.0) | 100.0 (97.7–100.0) | 100.0 (99.2–100.0) | 100.0 (97.7–100.0) |
| Sideways | 2 | 99.4 (96.5–99.9) | 96.2 (92.1–98.3) | 94.2 (91.7–95.9) | 88.8 (82.9–92.8) |
| Sideways | 3–6 | 0.0 (0.0–0.6) | 0.0 (0.0–0.6) | 0.0 (0.0–0.2) | 0.0 (0.0–0.6) |
| Up | 1 | 100.0 (97.7–100.0) | 100.0 (97.7–100.0) | 100.0 (99.2–100.0) | 100.0 (97.7–100.0) |
| Up | 2 | 98.8 (95.6–99.7) | 96.2 (92.1–98.3) | 93.5 (91.0–95.4) | 91.2 (85.8–94.7) |
| Up | 3 | 95.6 (91.2–97.9) | 94.4 (89.7–97.0) | 86.5 (83.1–89.2) | 82.5 (75.9–87.6) |
| Up | 4 | 96.2 (92.1–98.3) | 96.9 (92.9–98.7) | 85.4 (82.0–88.3) | 81.2 (74.5–86.5) |
| Up | 5 | 93.8 (88.9–96.6) | 90.6 (85.1–94.2) | 79.8 (76.0–83.1) | 52.5 (44.8–60.1) |
| Up | 6 | 0.0 (0.0–2.3) | 0.0 (0.0–2.3) | 0.0 (0.0–0.8) | 0.0 (0.0–2.3) |
| Down | 1 | 100.0 (97.7–100.0) | 100.0 (97.7–100.0) | 100.0 (99.2–100.0) | 100.0 (97.7–100.0) |
| Down | 2 | 97.5 (93.7–99.0) | 93.1 (88.1–96.1) | 91.2 (88.4–93.5) | 81.9 (75.2–87.1) |
| Down | 3–6 | 0.0 (0.0–0.6) | 0.0 (0.0–0.6) | 0.0 (0.0–0.2) | 0.0 (0.0–0.6) |

<sub>Percent of trials, with 95% CI in parentheses. Each entry is 160 trials (480 for planks); rows for 3–6 blocks pool four gap widths.</sub>

The game agreed without exception (Table 4). Fire crossed one-block gaps in all 2,880 trials. One block past the predicted limits and beyond, it crossed in 0 of 8,640. The odds do not taper toward zero with distance; the range simply ends. In Figure 1, the panel across a two-block gap burns while the one across a three-block gap is untouched.

<p align="center"><img src="../photos/pgap.jpg" width="800" alt="Figure 1"><br>Figure 1. Gap experiment, re-created: two empty blocks on the left, three on the right. (a) At ignition, (b) after 800 ticks, (c) after 1,200 ticks</p>

Inside the limit, longer-lasting and more ignitable materials did better. The hardest legal jump, five blocks up, separates them most clearly: logs made it 93.8% of the time, hay 90.6%, planks 79.8%, and wool 52.5% (chi-square test, p &lt; 0.001). Two pairs isolate the causes. Logs and planks differ only in burn value, and the slower-burning logs led by 14.0 points (Fisher's exact test, p &lt; 0.001). Hay and planks differ only in ignition value, and the more ignitable hay led by 10.8 points (p = 0.002). Wool ignites more easily than planks but seems to lose its footing first: the block holding the flame is gone before the jump succeeds.

<a name="c42"></a>

### 4.2 Firebreak width

For builders, three empty blocks between structures of equal height are enough. No fire crossed that gap in 960 trials over four materials, which puts the true chance below 0.4% with 95% confidence. Two blocks are nearly useless, failing 89–99% of the time. Between floors, where fire climbs, the safe gap is six.

Those figures assume objects that face each other squarely. A flame can move four blocks up and one across in a single step, so staggered roofs deserve more room, and nearby lava follows rules we did not test.

<a name="c43"></a>

### 4.3 Directional spread on walls

Fire on a wall behaves very differently depending on where it is headed (Table 5). On planks it climbed eight blocks in 38.2 s on average but needed 110.3 s to go eight blocks sideways, 2.9 times as long. The ratio was 2.5 for wool, 2.4 for leaves, and 6.7 for logs. The wall in Figure 2 burned the same way: the fire reached the top edge while most of the lower half was still intact.

<b>Table 5. Fire spread on walls: arrival rate and time</b>

| Material | Direction | Reached 4 blocks (%) | Mean time to 4 (s) | Median to 4 (s) | Reached 8 blocks (%) | Mean time to 8 (s) | Median to 8 (s) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Logs | Up | 96.0 (93.1–97.7) | 24.6 ± 1.5 | 23.0 | 96.0 (93.1–97.7) | 40.8 ± 2.4 | 39.0 |
| Logs | Sideways | 95.8 (93.9–97.2) | 68.6 ± 5.9 | 58.2 | 88.8 (86.1–91.1) | 274.6 ± 21.5 | 188.8 |
| Logs | Down | 94.7 (91.5–96.7) | 96.7 ± 11.6 | 70.0 | 81.0 (76.2–85.0) | 410.8 ± 35.1 | 353.2 |
| Planks | Up | 90.0 (86.1–92.9) | 22.9 ± 1.5 | 21.2 | 90.0 (86.1–92.9) | 38.2 ± 1.8 | 37.0 |
| Planks | Sideways | 79.8 (76.4–82.8) | 56.8 ± 2.0 | 53.8 | 35.7 (31.9–39.6) | 110.3 ± 5.5 | 102.1 |
| Planks | Down | 68.0 (62.5–73.0) | 68.3 ± 4.6 | 62.6 | 21.7 (17.4–26.7) | 120.3 ± 8.7 | 116.0 |
| Wool | Up | 78.3 (73.3–82.6) | 15.9 ± 1.1 | 14.5 | 77.3 (72.3–81.7) | 26.6 ± 1.3 | 24.6 |
| Wool | Sideways | 65.2 (61.3–68.9) | 36.8 ± 1.4 | 34.5 | 35.0 (31.3–38.9) | 66.8 ± 2.4 | 63.1 |
| Wool | Down | 49.7 (44.0–55.3) | 37.9 ± 2.4 | 35.0 | 18.0 (14.1–22.7) | 71.5 ± 5.5 | 67.8 |
| Leaves | Up | 79.3 (74.4–83.5) | 15.6 ± 1.2 | 14.0 | 79.0 (74.0–83.2) | 26.7 ± 1.2 | 26.8 |
| Leaves | Sideways | 65.0 (61.1–68.7) | 37.4 ± 1.7 | 33.4 | 37.0 (33.2–40.9) | 64.9 ± 2.1 | 63.0 |
| Leaves | Down | 47.3 (41.8–53.0) | 39.7 ± 3.4 | 34.8 | 14.7 (11.1–19.1) | 66.1 ± 4.7 | 64.8 |

<sub>300 trials up and down; 600 sideways (left and right combined). Times include only fires that arrived; ± gives the 95% CI.</sub>

<p align="center"><img src="../photos/pwall.jpg" width="800" alt="Figure 2"><br>Figure 2. Plank wall experiment, re-created, after (a) 300, (b) 1,200, (c) 1,800, and (d) 2,400 ticks</p>

Survival shows the contrast better than speed. On planks, every one of the 270 fires that climbed four blocks went on to climb eight. Sideways, only 214 of 479 did; downward, 65 of 204. A climbing flame can reach four blocks ahead, so it probably has several chances to find new fuel before it dies. A creeping flame has to win each block in turn. Downward spread took about as long as sideways spread, 1.0–1.1 times on planks, wool, and leaves and 1.5 times on logs, as expected from equal odds one block to the side and one block down, but it failed more often in every material.

<a name="c44"></a>

### 4.4 Survivorship bias in arrival times

Logs look like slow fuel. Sideways fires took 274.6 s on average to cover eight blocks on logs, 2.5 times as long as on planks. Yet 88.8% of them got there, against 35.7% on planks. Which material spreads fire better?

The averages mislead because only arrivals are timed. On planks a delayed fire runs out of wood and never enters the data. On logs, which burn away at 1/4 the rate, it lingers and eventually arrives, dragging the mean upward; the median, 188.8 s, is far lower. Judged by successful fires alone, the more dangerous material appears safer. Real fire data that record only the fires that spread invite the same mistake.

<a name="c45"></a>

### 4.5 Comparison with real flame spread

Real fire climbs too, so the game has the direction right. As a rough gauge, plugging the time ratios into the slope relation of Section 2 makes a plank wall equivalent to a hill of ln 2.88 / 0.069 ≈ 15° and a log wall to one of about 28° [10]. The formula was fitted to grass and forest fires, not walls, so these angles only convey scale.

Where the game goes wrong is in how dependable the climb is. Wood in the laboratory stopped supporting upward spread without outside heat [11], [12]. In Minecraft, with no outside heat, 90.0% of plank walls and 96.0% of log walls burned eight blocks up, and no fire that reached four failed to reach eight. We compare only ratios and success rates here, because a day in the game lasts 20 minutes and its seconds cannot be read as ours.

<a name="c5"></a>

## 5. Critical Density of Log Forests

<a name="c51"></a>

### 5.1 Density and crossing probability

Forests of oak log columns, five blocks tall on a 32 × 32 floor, switch from safe to doomed over a narrow range of density. At 0.16, fire crossed none of 100 forests. At 0.24 it crossed 39, at 0.28 it crossed 74, and at 0.36 it crossed all 100 (Table 6, Figure 3).

<p align="center"><img src="figures/fig3.en.svg" alt="Forests crossed by fire, by forest size" width="600"><br>Figure 3. Forests crossed by fire, by forest size<br><sub>Vertical axis: percentage of forests crossed. Points are measurements, vertical bars 95% CIs, and curves fits of Eq. (3).</sub></p>

<b>Table 6. Log forests crossed by fire, by density</b>

| Density p | L = 24 | L = 32 | L = 48 |
|:---:|:---:|:---:|:---:|
| 0.16 | 2/50 (33) | 0/100 (26) | – |
| 0.18 | 6/50 (43) | 6/100 (33) | 0/46 (21) |
| 0.20 | 10/50 (49) | 8/100 (36) | 0/46 (26) |
| 0.22 | 15/50 (53) | 18/100 (47) | 1/46 (33) |
| 0.24 | 33/50 (65) | 39/100 (54) | 8/46 (41) |
| 0.26 | 29/50 (67) | 55/100 (62) | 25/46 (55) |
| 0.28 | 40/50 (77) | 74/100 (72) | 33/46 (67) |
| 0.30 | 44/50 (81) | 84/100 (79) | 43/46 (79) |
| 0.32 | 48/50 (86) | 98/100 (87) | 44/46 (86) |
| 0.36 | 50/50 (92) | 100/100 (92) | – |

<sub>Forests crossed / forests lit, with the mean percentage of blocks burned in parentheses. H = 5, Normal difficulty.</sub>

The fitted critical density is 0.254 (95% CI 0.250–0.258), and the data show no significant departure from the logistic curve (p = 0.17). A forest that is three-quarters empty is already a coin flip.

Failing to cross is not the same as doing no harm. At 0.16, where no fire crossed, 26% of the blocks still burned, since the clusters along the lit edge went up before the path ran out (Figure 4b). Fires near the threshold were also slow, perhaps because the only connected routes wind. Crossing took 1,202 s on average at a density of 0.20 (only 8 fires, so take the figure loosely) and 644 s at 0.36.

<p align="center"><img src="../photos/pforest.jpg" width="800" alt="Figure 4"><br>Figure 4. Log forest experiment, re-created (L = 32, H = 5). Density 0.16 (a) after 2,000 ticks and (b) once the fire was out; density 0.36 (c) after 2,000 ticks and (d) once the fire was out. The fire burned 29% of the blocks in (b) and 93% in (d)</p>

<a name="c52"></a>

### 5.2 Effect of forest size

In a small forest a lucky chain of trees can carry fire across even when trees are sparse. Luck runs out over distance. The critical density rose from 0.239 to 0.254 to 0.263 as forests grew from 24 to 32 to 48 blocks on a side; the first step was significant at p &lt; 0.001 and the second at p = 0.006. The curve also steepened, with k going from 35.8 to 68.9.

Percolation theory predicts that sort of sharpening. In two dimensions the slope should grow as L<sup>0.75</sup> (that is, L<sup>1/ν</sup> with ν = 4/3). We measured an exponent of 0.94 ± 0.37, which is compatible but, with three sizes, far from proof. Taking the theory at its word and extrapolating to an endless forest gives a critical density of 0.298 ± 0.016. From here on, "critical density" means the value for 32 × 32 forests.

<a name="c53"></a>

### 5.3 Neighborhood and geometric lower bound

Which trees can ignite which? Section 4 answers that: flames cross two empty blocks, and they may step diagonally. Working through the cases, one column can light another when their offsets satisfy |Δx| ≤ 3, |Δz| ≤ 3, and |Δx| + |Δz| ≤ 4. That makes 36 neighbors (Figure 5), nine times as many as the simplest forest-fire model allows.

<p align="center"><img src="figures/fig5.en.svg" alt="The 36 neighbors fire can reach, seen from above" width="600"><br>Figure 5. The 36 neighbors fire can reach, seen from above</p>

If every one of those neighbors caught fire without fail, how sparse could a forest be and still burn? We filled large grids one random cell at a time until opposite edges connected. On a 512 × 512 grid this happened at a density of 0.115 on average (30 runs, standard error 0.0006). The number is credible: multiplied by the neighbor count it gives about 4.2, between the 4.0 implied by the published 24-neighbor threshold and the limiting value of 4.51 for very large neighborhoods [13].

The game's 0.254 is about 2.2 times that floor. Being within reach is not enough; a flame with a 2% chance per try must succeed before its column is gone. At the critical density a tree has 36 × 0.254 ≈ 9.1 neighbors on average where about 4.2 would do if ignition were certain, as though each neighbor caught fire a little under half the time. Neighbors do not catch fire independently, so this is a back-of-the-envelope figure.

The four-neighbor threshold of 0.592 errs in the other direction, and dangerously. A player who trusted it would plant a forest more than twice as dense as fire needs.

<a name="c54"></a>

### 5.4 Effect of tree height

Height makes forests easier to burn (Figure 6). The critical density fell from 0.575 for columns one block tall to 0.398 at two, 0.311 at three, 0.254 at five, and 0.223 at eight, with no overlap between the intervals of successive heights.

<p align="center"><img src="figures/fig6.en.svg" alt="Forests crossed by fire, by tree height" width="600"><br>Figure 6. Forests crossed by fire, by tree height<br><sub>Vertical axis: percentage of forests crossed. Points are measurements, vertical bars 95% CIs, and curves fits of Eq. (3).</sub></p>

Tall columns hold more fuel and face their neighbors along more blocks. The benefit fades: the second block lowers the threshold by 0.177, while going from five blocks to eight lowers it by only 0.031. It has to fade, because height adds no new neighbors. There are still 36, so the threshold cannot sink below 0.115.

One-block trees come close to the four-neighbor value of 0.592, which looks like a vindication of the simple model. It is not. Fire still jumps two blocks between them; it just succeeds less often, and the numbers happen to meet.

<a name="c55"></a>

### 5.5 Effect of difficulty

Difficulty appears in Eq. (2), so Hard mode ought to burn faster. For wood it barely can. With g = 5, Peaceful and Normal both give a 2% chance at every age, and Hard gives 3% only for flames aged 0–3. Rounding down erases the rest.

Our forests bear this out, with critical densities of 0.258 on Peaceful, 0.254 on Normal, and 0.249 on Hard. Peaceful and Normal did not differ significantly (p = 0.27), nor did the two together against Hard (a gap of 0.006 ± 0.007, p = 0.09). Jump limits held as well: in 2,880 trials past the limit on Peaceful and Hard, fire never crossed. Materials with other ignition values could respond differently.

<a name="c6"></a>

## 6. Effect of Material on Forest Fires

<a name="c61"></a>

### 6.1 Comparison of four materials

Leaves and wool are the easiest of our forest materials to ignite, with six times the ignition value of logs. A forest of them should be a tinderbox. It is closer to a firebreak.

<p align="center"><img src="figures/fig7.en.svg" alt="Forests crossed by fire, by material" width="600"><br>Figure 7. Forests crossed by fire, by material<br><sub>Vertical axis: percentage of forests crossed. Points are measurements, vertical bars 95% CIs, and curves fits of Eq. (3). Leaves and wool have no critical density and therefore no curve.</sub></p>

<b>Table 7. Forests of other materials crossed by fire, by density</b>

| Density p | Planks | Leaves | Wool |
|:---:|:---:|:---:|:---:|
| 0.30 | 0/50 (34) | – | – |
| 0.35 | 0/50 (39) | – | – |
| 0.40 | 5/50 (41) | 0/50 (42) | 0/50 (43) |
| 0.45 | 5/50 (45) | 2/50 (48) | 3/50 (47) |
| 0.50 | 12/50 (50) | 3/100 (51) | 0/50 (49) |
| 0.55 | 28/50 (61) | 1/50 (51) | 1/50 (52) |
| 0.60 | 35/50 (69) | 7/100 (54) | 1/50 (52) |
| 0.65 | – | 0/50 (53) | 2/50 (53) |
| 0.70 | 48/50 (84) | 5/100 (54) | 1/50 (53) |
| 0.80 | – | 2/100 (51) | 2/50 (51) |
| 0.90 | – | 3/50 (48) | 2/50 (47) |
| 1.00 | – | 1/50 (44) | 1/50 (44) |

<sub>Forests crossed / forests lit, with the mean percentage of blocks burned in parentheses. H = 5, L = 32, Normal difficulty. Leaves at densities 0.5–0.8 pool two runs.</sub>

Fire crossed 24 of 700 leaf forests (3.4%, 95% CI 2.3–5.1%) and 13 of 500 wool forests (2.6%, 1.5–4.4%), and planting more did not help it (Figure 7, Table 7). With every cell filled, fire crossed 1 forest in 50 for each material. There is no critical density to report. Planks sit in between, at 0.549, more than double the value for logs. Table 8 collects the thresholds for every condition.

<b>Table 8. Critical density under each condition</b>

| Material | Height H | Side L | Difficulty | Trials | p<sub>50</sub> (95% CI) | Slope k |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Logs | 5 | 24 | Normal | 500 | 0.239 (0.232–0.246) | 36 ± 6 |
| Logs | 5 | 32 | Normal | 1000 | 0.254 (0.250–0.258) | 44 ± 5 |
| Logs | 5 | 48 | Normal | 368 | 0.263 (0.258–0.268) | 69 ± 14 |
| Logs | 1 | 32 | Normal | 450 | 0.575 (0.564–0.586) | 31 ± 6 |
| Logs | 2 | 32 | Normal | 400 | 0.398 (0.387–0.409) | 32 ± 6 |
| Logs | 3 | 32 | Normal | 400 | 0.311 (0.303–0.320) | 41 ± 8 |
| Logs | 8 | 32 | Normal | 400 | 0.223 (0.216–0.230) | 52 ± 11 |
| Planks | 5 | 32 | Normal | 400 | 0.549 (0.534–0.564) | 20 ± 4 |
| Leaves | 5 | 32 | Normal | 700 | None | – |
| Wool | 5 | 32 | Normal | 500 | None | – |
| Logs | 5 | 32 | Peaceful | 500 | 0.258 (0.252–0.263) | 51 ± 9 |
| Logs | 5 | 32 | Hard | 500 | 0.249 (0.244–0.255) | 46 ± 8 |

<sub>From the logistic fit of Eq. (3); ± gives the 95% CI.</sub>

These fires do not run out of forest. At a density of 0.8 about half the leaf blocks were still standing when the last flame died. They run out of footing: the flame eats the block it depends on before it has managed to move.

<a name="c62"></a>

### 6.2 Ratio of spread to consumption

One ratio sorts the materials. Divide the chance that a new flame lights a given neighboring cell by the chance, b/300, that it destroys a block beside it. The result estimates how many times fire is handed on, per cell, in the lifetime of one block. It comes to 0.02 / (5/300) = 1.2 for logs, 0.02 / (20/300) = 0.3 for planks, and 0.03 / (60/300) = 0.15 for leaves and wool.

The thresholds follow the same order: lowest for logs, higher for planks, absent for the other two. Ignition value hardly enters, since a sixfold increase moves the numerator only from 2% to 3%, while burn value acts at full strength. In this game a dangerous fuel is not one that lights easily. It is one that lasts.

We would not push the ratio further than an ordering. It ignores the aging of flames, blocks lit on several sides, and the longer odds overhead, and we did not grow forests of hay, whose mix of values would test it best.

<a name="c7"></a>

## 7. Energy Content of Fuels

<a name="c71"></a>

### 7.1 Furnace fuel efficiency

Furnaces are perfectly consistent: ten trials per fuel gave ten identical counts (Table 9). They are not consistent with conservation of energy.

<b>Table 9. Furnace fuel efficiency</b>

| Fuel | Items loaded | Items smelted | Smelted per item | Coal = 1 |
|:---:|:---:|:---:|:---:|:---:|
| Coal | 1 | 8 | 8 | 1 |
| Charcoal | 1 | 8 | 8 | 1 |
| Block of coal | 1 | 80 | 80 | 10 |
| Lava bucket | 1 | 100 | 100 | 12.5 |
| Blaze rod | 1 | 12 | 12 | 1.5 |
| Dried kelp block | 1 | 20 | 20 | 2.5 |
| Oak log | 10 | 15 | 1.5 | 0.1875 |
| Oak planks | 10 | 15 | 1.5 | 0.1875 |
| Stick | 10 | 5 | 0.5 | 0.0625 |
| White wool | 10 | 5 | 0.5 | 0.0625 |

<sub>Ten trials per fuel; all ten gave the same count.</sub>

Nine pieces of coal smelt 72 items, but pressed into a block they smelt 80, a gain of about 11%. A log smelts 1.5 items; saw it into four planks and the same wood smelts 6, or 4 if the planks become eight sticks. Charcoal is the best bargain. Spending one item's worth of heat to char a log returns charcoal good for 8, a net 7, about 4.7 times what the log gives directly. Real charcoal always holds less energy than the wood it came from. In the game, fuel value is a label on each item, not a quantity that crafting preserves.

<a name="c72"></a>

### 7.2 Energy content of real materials

What would the real materials deliver? A piece of coal, 1/9 m³ at 850 kg/m³, weighs 94.4 kg and holds about 2.74 GJ. A cubic meter of dry oak at 500 kg/m³ holds 9.5 GJ. A cubic meter of lava cooling from 1,200 °C to 20 °C gives up 2,600 kg × (1.2 kJ/(kg·K) × 1,180 K + 396 kJ/kg) ≈ 4.71 GJ.

<b>Table 10. Real energy content and in-game fuel value</b>

| Fuel | Real energy (GJ) | Real ratio (coal = 1) | Game ratio (coal = 1) | Game ÷ real |
|:---:|:---:|:---:|:---:|:---:|
| Coal | 2.74 | 1.00 | 1 | 1 |
| Block of coal | 24.65 | 9.00 | 10 | 1.11 |
| Oak log | 9.50 | 3.47 | 0.1875 | 0.0541 |
| Lava | 4.71 | 1.72 | 12.5 | 7.27 |

<sub>Coal is 1/9 m³; all others are 1 m³. In the last column, values below 1 mean the game undervalues the fuel, and values above 1 mean it overvalues it.</sub>

Measured against coal, a real log is worth 3.47 pieces and the game pays 0.19, short by a factor of about 18.5. Real lava is worth 1.72 pieces and the game pays 12.5, too much by a factor of about 7.3 (Table 10). Coal blocks alone come out nearly right, within a factor of 1.1.

<a name="c73"></a>

### 7.3 Direct comparison of logs and lava

Those factors lean on one shaky number, the mass of a piece of coal. The 850 kg/m³ figure is for loose lumps with air between them. Treat the block as solid coal at an assumed 1,350 kg/m³, and a piece holds 4.35 GJ; logs are then short by about 11.6 and lava over by about 11.5.

So drop coal and compare logs with lava directly. In reality a block of log releases 9.5 / 4.71 ≈ 2.0 times the heat of a block of lava. In a furnace, a log smelts 1.5 items and lava 100, a ratio of 0.015. The game is off by a factor of about 134. With oak anywhere from 400 to 600 kg/m³ and lava anywhere from 4.10 to 5.75 GJ, the factor stays between 88 and 185.

The intuition behind the game's choice is easy to share. Lava looks like the most energetic thing in the world. But being hot and holding a lot of heat are different properties. Lava has only its cooling to offer, 1.81 MJ/kg. Wood reacts with oxygen from the air and yields 19 MJ/kg, about ten times as much.

We compare stored energy only. A real furnace also has a flame temperature and losses, neither of which the game represents. Sticks, wool, blaze rods, and dried kelp blocks were left out of the real-world comparison because we could not establish a volume or energy content for them.

<a name="c8"></a>

## 8. Omitted Physics

<a name="c81"></a>

### 8.1 Oxygen

A block of oak needs 9,500 MJ / 13.1 MJ/kg ≈ 725 kg of oxygen, the content of about 2,600 m³ of air, or a cube 13.7 m (45 ft) on a side. Our sealed rooms held 26 m³. The 7.27 kg of oxygen inside could support about 95 MJ of burning, 1.0% of the log. If flames are assumed to fail once oxygen drops to 15%, only about 0.3% would burn. A real log in that room would end up scorched and otherwise whole.

<b>Table 11. How long fire lasted in sealed and open rooms</b>

| Conditions | Trials | Logs left | Mean (s) | Median (s) | Interquartile range (s) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Sealed | 300 | 0 | 52.4 ± 5.0 | 40.6 | 27.8–59.1 |
| Open | 300 | 0 | 53.4 ± 5.6 | 39.8 | 26.0–62.1 |

<sub>Time from ignition to the last flame seen; ± gives the 95% CI.</sub>

In the game, all 300 logs in sealed rooms burned to nothing, as did all 300 in open rooms (Table 11). The last flame was seen after 52.4 s on average in sealed rooms and 53.4 s in open ones, with no significant difference (Mann-Whitney test, p = 0.86).

A null result is weak evidence taken alone, and ours could hide a small effect: the interval for the difference runs from −8.4 s to 6.5 s. The stronger evidence is the empty floor. Limited air should have saved about 99% of each log, and it saved none. With no oxygen check in the code either, the conclusion is safe.

<a name="c82"></a>

### 8.2 Fuel consumption

Every one of 100 fires on netherrack was still burning after 30,000 ticks, 25 minutes of play. All 100 on plain stone were out (Figure 8). Netherrack has no burn value, so nothing is used up; the flame shines indefinitely on no fuel at all. It would be tempting to call netherrack a very slow fuel, but the code exempts it from the extinction rules by name rather than by rate.

<p align="center"><img src="../photos/pnether.jpg" width="800" alt="Figure 8"><br>Figure 8. Fire on netherrack (back row) and stone (front row), (a) at ignition and (b) after 6,000 ticks</p>

<a name="c83"></a>

### 8.3 Radiant heat from lava

Fresh lava should be painful to stand near. A surface at 2,190 °F (1,200 °C) with an assumed emissivity of 0.9 radiates about 240 kW/m². NOAA lists 2 kW/m² as painful within 60 seconds, 5 kW/m² as enough for second-degree burns, and 10 kW/m² as potentially lethal [8]. Facing one square meter of lava, a person would meet those levels at about 6.2 m, 3.9 m, and 2.8 m (20, 13, and 9 ft).

Lava in our test lay flush with the floor, facing up, which spares a bystander some of that. For a body centered at an assumed height h = 0.7 m and a horizontal distance d, the flux becomes q = εσT⁴A h d / (π(h² + d²)²). It is still about 5.3 kW/m² with one empty block in between (d = 2 m), and it falls to 2 kW/m² at about 2.9 m. Right beside the lava (d = 1 m) the formula gives about 24 kW/m², though treating the surface as a point is crude at that range.

The cows did not notice. Forty of them stood 0, 1, 3, or 6 blocks from lava for 25 minutes, and none lost any health. The ten placed in the lava all died, so the health readings worked. Our fluxes are upper bounds, since real lava crusts over within a short time, and the thresholds were set for people. Neither caveat explains 25 comfortable minutes at arm's length.

<a name="c84"></a>

### 8.4 Common features of the omissions

All three omissions are of the same kind. A block in Minecraft consults its neighbors and nothing else. Oxygen, temperature, and radiation are fields, spread through the space between things, and a system that only asks what is next door has nowhere to keep them. Flames that leap several blocks may stand in for sparks and radiant ignition, but they act on wood and never on skin.

<a name="c9"></a>

## 9. Discussion

<a name="c91"></a>

### 9.1 Consistency of rules, theory, and measurement

Rules, theory, and measurement largely agree (Table 12). Jump limits derived on paper matched the game exactly, and our independent simulation landed close to the measured probabilities and times. We take that as good evidence that we read the code correctly.

<b>Table 12. Predictions and measurements</b>

| Quantity | Source of prediction | Predicted | Measured |
|:---:|:---:|:---:|:---:|
| Longest jump (sideways / up / down) | Rules | 2 / 5 / 2 blocks | 2 / 5 / 2 blocks |
| Items smelted by coal / lava / log | Rules | 8 / 100 / 1.5 | 8 / 100 / 1.5 |
| Planks, crossing 2 blocks sideways | Simulation, 200 runs | 93.5% | 94.2% |
| Planks, crossing 5 blocks up | Simulation, 200 runs | 76.0% | 79.8% |
| Plank wall, mean time 8 blocks up | Simulation, 150 runs | 38.9 s | 38.2 s |
| Plank wall, mean time 8 blocks sideways | Simulation, 150 runs | 114.7 s | 110.3 s |
| Log forest crossed at density 0.24 | Simulation, 60 runs | 38% | 39% |
| Log forest crossed at density 0.28 | Simulation, 60 runs | 77% | 74% |
| Exponent of the threshold slope, 1/ν | 2D percolation | 0.75 | 0.94 ± 0.37 |

<sub>The simulation is our own program reproducing the fire block rules.</sub>

Percolation gets two things right. It supplies a floor under the critical density, and it predicts that larger forests have sharper thresholds. What it misses is burnout. Fires die in forests that are fully connected on the map, because ignition is a gamble and the fuel is disappearing in the meantime. Geometry sets the floor; the race between spreading and burning out decides how far above it the threshold sits.

<a name="c92"></a>

### 9.2 Sensitivity of the energy comparison

Every combination of assumptions we tried left logs undervalued and lava overvalued (Table 13). The size of each error against coal moves a good deal with coal's density, and we advise against quoting it as a single number. The log-to-lava factor does not depend on coal and never fell below 88.

<b>Table 13. How the energy comparison depends on assumptions</b>

| Value changed | Log undervalued by | Lava overvalued by | Log–lava mismatch |
|:---:|:---:|:---:|:---:|
| Baseline | 18.5 | 7.3 | 134 |
| Coal at 27 GJ/t | 19.9 | 6.8 | 134 |
| Coal at 31 GJ/t | 17.3 | 7.8 | 134 |
| Coal at 1,350 kg/m³ | 11.6 | 11.5 | 134 |
| Oak at 400 kg/m³ | 14.8 | 7.3 | 108 |
| Oak at 600 kg/m³ | 22.2 | 7.3 | 161 |
| Lava heat of 4.10 GJ | 18.5 | 8.4 | 155 |
| Lava heat of 5.75 GJ | 18.5 | 6.0 | 110 |

<sub>All values are factors. The first two columns use one piece of coal as the reference; the last does not involve coal.</sub>

<a name="c93"></a>

### 9.3 Alternative explanations

<b>Did sprinting distort the fires?</b> Unlikely. Updates and measurements both count ticks, and an independent simulation agrees with the results.

<b>Were the logs too small to use up the air?</b> The reverse is true. Each room held oxygen for about 1% of its log.

<b>Did the leaves decay instead of burning?</b> We placed them with decay disabled, and wool, which never decays, behaved the same way.

<b>Is the fuel table a design choice?</b> Quite possibly. A lava bucket is a chore to fetch and does not stack, so a generous payoff makes sense as game balance. We can measure the mismatch but not the motive.

<a name="c94"></a>

### 9.4 Limitations

Our trees are bare columns of equal height. Real Minecraft trees wrap a log trunk in leaves, two materials with opposite behavior, so the thresholds here should not be applied to a natural forest. We stopped at 48 × 48, excluded rain, humid biomes, and lava ignition, and tested one version.

No player was online; we kept the area loaded by command. The wiki says that fire needs a player nearby to spread [6], but on our 1.21.1 server it spread without one. We did not look into whether versions differ on this.

Two irregularities should be on record. In 4 of the 368 largest forests, something was still burning after 90,000 ticks; fire had already crossed all four, so only their burned fractions may be slightly low. And the first leaf run logged one out-of-memory error while saving the world. We repeated the four densities the two runs share with new layouts and got 12 crossings in 200 against 5 in the first run, not a significant difference (Fisher's exact test, p = 0.13), so the runs are pooled.

Three inputs are assumptions we could not trace to a primary source: the density of solid coal, the density of oak, and the emissivity of lava. Wood energy is for oven-dry wood, and damp wood would yield less.

<a name="c95"></a>

### 9.5 Strength of evidence

Table 14 ranks our main claims by the support behind them. Those backed by both code and measurement come first; those that rest on assumed values or on interpretation deserve more caution.

<b>Table 14. Support for the main claims</b>

| Claim | Basis | Confidence |
|:---:|:---:|:---:|
| Fire never jumps more than 2 blocks sideways or down, or 5 up | Rules and measurement agree | High |
| The game computes neither oxygen nor radiant heat from lava | Rules and measurement agree | High |
| Log forests have a critical density of about 0.25 (H = 5, L = 32) | 1,000 trials | High |
| Fires in leaf and wool forests usually put themselves out | Measurement, simulation | High (for forests 5 blocks tall) |
| The game undervalues logs and overvalues lava | Measurement; calculation from published and assumed values | High for direction, moderate for size |
| The geometric minimum density is 0.115 | Numerical calculation | Moderate |
| An endless forest would have a critical density of about 0.30 | Extrapolation from three sizes | Low |
| Logs look slower because fires that died are not timed | Interpretation of the measured distribution | Moderate |
| Radiant heat 1 m from lava is enough to burn skin | Calculation from assumptions; upper bound | Moderate |

<a name="c10"></a>

## 10. Conclusion

<b>Reach.</b> Fire jumps two empty blocks sideways or down and five up, never more in 8,640 attempts. It climbs faster than it creeps, taking 2.9 times as long to go eight blocks sideways as up on planks, and it climbs far more dependably.

<b>Forests.</b> Five-block log forests on a 32 × 32 floor reach even odds of burning through at a density of 0.254. The 36-neighbor geometry sets a floor of 0.115, the four-neighbor model's 0.592 is far too high, and burnout accounts for the space in between.

<b>Height and material.</b> Taller trees lower the threshold, from 0.575 at one block to 0.223 at eight. Faster-burning material raises it, to 0.549 for planks, and removes it altogether for leaves and wool, where fire crossed 1 full forest in 50.

<b>Fuel.</b> Real wood gives about 2.0 times the heat of the same volume of lava. In a furnace, lava does about 67 times the work of a log. The mismatch is a factor of about 134, or 88–185 over the range of our assumptions.

<b>Omissions.</b> The game ignores oxygen and radiant heat, and on netherrack it ignores fuel as well.

So Minecraft's fire is a good model of one thing. Set a chance of spreading against a chance of burning out, and thresholds, climbing flames, and self-extinguishing fuels appear without any mention of heat. What cannot appear is energy itself. This is fire as a pattern, not as physics.

The obvious next experiment is a natural forest. Leaves might bridge the gaps between trunks, or they might burn out and break the chain, and nothing here says which. Rain, humid biomes, lava ignition, other versions, and forests large enough to pin down the exponent all remain open.

<a name="ref"></a>

## References

[1] Forest Research. (n.d.). Typical calorific values of fuels. https://www.forestresearch.gov.uk/tools-and-resources/biomass-energy-resources/reference-biomass/facts-figures/typical-calorific-values-of-fuels/

[2] Grassberger, P. (2002). Critical behaviour of the Drossel-Schwabl forest fire model. New Journal of Physics, 4, 17. https://doi.org/10.1088/1367-2630/4/1/317

[3] Huggett, C. (1980). Estimation of rate of heat release by means of oxygen consumption measurements. Fire and Materials, 4(2), 61-65.

[4] Lesher, C. E., &amp; Spera, F. J. (2015). Thermodynamic and transport properties of silicate melts and magma. In The Encyclopedia of Volcanoes (2nd ed., pp. 113-141). Academic Press. https://doi.org/10.1016/B978-0-12-385938-9.00005-5

[5] Malarz, K., &amp; Galam, S. (2005). Square lattice site percolation at increasing ranges of neighbor interactions. Physical Review E, 71, 016125. https://doi.org/10.1103/PhysRevE.71.016125

[6] Minecraft Wiki. (n.d.). Fire. https://minecraft.wiki/w/Fire

[7] Mojang Studios. (2024). Minecraft: Java Edition (Version 1.21.1) [Video game].

[8] National Oceanic and Atmospheric Administration, Office of Response and Restoration. (n.d.). Thermal radiation levels of concern. https://response.restoration.noaa.gov/node/370

[9] Nilsson, M., &amp; Van Hees, P. (2014). Advantages and challenges with using hypoxic air venting as fire protection. Fire and Materials, 38(5), 559-575. https://doi.org/10.1002/fam.2197

[10] Noble, I. R., Bary, G. A. V., &amp; Gill, A. M. (1980). McArthur's fire-danger meters expressed as equations. Australian Journal of Ecology, 5, 201-203.

[11] Saito, K., Quintiere, J. G., &amp; Williams, F. A. (1986). Upward turbulent flame spread. In Fire Safety Science: Proceedings of the First International Symposium (pp. 75-86).

[12] Saito, K., Williams, F. A., Wichman, I. S., &amp; Quintiere, J. G. (1989). Upward turbulent flame spread on wood under external radiation. Journal of Heat Transfer, 111, 438-445.

[13] Xun, Z., Hao, D., &amp; Ziff, R. M. (2021). Site percolation on square and simple cubic lattices with extended neighborhoods and their continuum limit. Physical Review E, 103, 022126.
