This section will cover the formula used as well as the [assumptions](#assumptions)  and reasoning for the assumptions made. Calculations are done for all the possible combinations before ranking the combinations from highest damage to lowest damage.

## Damage Formula
![Full Damage Equation](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/fde.PNG)

The damage formula can be split into 3 parts:
1. Damage dealt by unit 
2. Damage mitigation by enemy
3. Elemental resistances mitigation/Others

### Damage dealt by unit
This portion of the equation is used to determine the flat damage dealt by the units. Attack Buff and Skill Multiplier is both assumed to be 1 as they do not affect the optimization in any way. 

When a sub is changed, the only variables affected are Attack Stats and Trait Bonuses. 3.6 can be ignored as well, but it is kept to obtain a flat unmitigated damage that is precise yet inaccurate.

Hence, the simplified damage formula is given by: 

![Simplified Damage Equation](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/sde.PNG)

#### Attack Stats
Attack Stats can be calculated in the following manner:

![AS1](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/as1.PNG)

If the sub units are of the same face as the main unit, use 0.4 instead of 0.3. If it is magical units calculation, replace P.Atk with M.Atk. This formula works for hp and def too. 

The values will be different from what is displayed in game as the game rounds down the value after multiplication before summation. The bonus stats from trials/affinity only applies to Main Unit, accurate stats of sub units can be obtained from Menu>Gallery.

However for the case of the sub optimizer, Bonus stats from Trials/Affinity is not included as it does not affect best results. Explanation can be found below in the [assumptions  section.](#assumptions) 

####  Trait Bonuses
Trait bonuses is obtained in this manner:
![Trait Bonus](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/as2.PNG)

The trait bonuses are obtained via the summation of the percentages, as per datamined formula.

### Enemy Damage Mitigation
![edm](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/edm1.PNG)

Enemy damage mitigation is not required for sub optimization as it does not affect the order of most optimal setup.

![edm](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/edm2.PNG)

If we subtract 100 damage due to enemy defense etc

![edm](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/edm3.PNG)

The results is still the same and the order does not change.

### Elemental Resistances Mitigation/Others
![erm](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/erm1.PNG)

Element Bonus refers to enemy receiving extra damage from elements that they are weak to. 

Element Resist refers to the % elemental resistances that the enemy have

God Blow Resist would be found on enemy such as frogs, which sets Aqua's Super God Blow damage to 10

As for the last part on random number, it is used to give a range of damage dealt by the unit. Damage dealt by unit will differ by a factor of 0.95 to 1.05 depending on RNG.

Following the same logic of the previous section, Elemental resistance/bonus does not affect order of the most optimal setup. Neither does the god blow resist nor damage range.

### Assumptions

1. The Sub Optimizer focuses on optimization via damage dealt.  
2. Element used for optimization depends on element of Skill 1 and Skill 2
3. There is no max elemental magical setup due to majority of magic units having a basic attack with element except for wiz and megumin
4. The maximum physical attack setup focuses for optimizing based on basic attack while maximum elemental physical attack focuses on optimizing for skill 1 and 2
5. Bonus Stats from Trials and Affinity is not included for optimization as they only apply to main unit and do not affect order of most optimal unit.

#### Calculations for Bonus Stats
td;dr: Order of most optimal setup to least optimal setup is the same. If both trait bonuses are the same and stats are different, difference between most optimal setup and 2nd most optimal setup remains the same. If trait bonuses are different and stats are the same, the difference between most optimal setup and 2nd most optimal setup is amplified, order is still the same.

To study why the bonus stats do not matter, we will need to explore 2 cases.
1. The most optimal setup and 2nd most optimal setup has the same trait bonuses but different stats
2. The most optimal setup and the 2nd most optimal setup have different trait bonuses but same stats

Case 1: Same Trait Bonus with Different Stats

|         | Trait Bonus | Stats | Bonus Stats from Affinity/Trials | Total Stats |
| ------- | ----------- | ----- | -------------------------------- | ----------- |
| Setup 1 | 1.2         | 80    | +20                              | 100         | 
| Setup 2 | 1.2         | 70    | +20                              | 90          |

![stb](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/stb1.PNG)

As seen, bonus stats do not affect the order when trait bonus are the same and the difference between most optimal and 2nd most optimal setup is the same.

Case 2: Different Trait Bonus with Same Stats

|         | Trait Bonus | Stats | Bonus Stats from Affinity/Trials | Total Stats |
| ------- | ----------- | ----- | -------------------------------- | ----------- |
| Setup 1 | 1.2         | 80    | +20                              | 100         | 
| Setup 2 | 1.1         | 80    | +20                              | 100          |

![stb](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/stb2.PNG)

As seen, the order of the most optimal setup and the 2nd most optimal setup is not affected. Furthermore, it widens the gap between most optimal and the 2nd most optimal setup. This effect is negligible when it comes to sorting based on damage as most optimal setup typically has the highest stats/trait bonuses. 

## Recovery Formula:
The recovery formula can be simplified as follows:

![fre](https://github.com/GenesiaW/KonoFan-Sub-Optimizer/blob/main/wikiimages/fre.PNG)

Following the same logic as damage calculation, the skill multiplier is negligible when it comes to optimizing for most recovery.