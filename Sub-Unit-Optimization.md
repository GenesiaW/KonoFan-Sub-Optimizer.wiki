Starting off at the homepage, there is a table on the right shows the results for single unit sub optimization. The 4 categories listed are:

1. Max Physical Attack
2. Max Elemental Physical Attack
3. Max Magical Attack
4. Max Recovery

Underneath the headings are the sub units combination which will provide the maximum value for each category listed above. On the left, there is a Rank 1 to Rank 5 selector. The rank selector allows for the selection of the most optimal Sub Unit combination (Rank 1) to the 5th optimal setup (Rank 5).

Note: 
- The optimization is done based on the element of the unit's skill 1 and skill 2.
- The values calculated and ranked are the raw unmitigated damage without any skill multiplier.
- The damage calculation formula used can be found on the internet. Since it is raw unmitigated damage, it does not account for the enemy's def/m def stats. Hence, it does not reflect the damage dealt on units as shown in the game.
- For max magical setup, the results refer to max elemental magical setup as most magic units have the same element for skill 1, skill 2 and basic attack. Only a minority (Only Wiz for non-elemental magical basic and Megumin with non-elemental physical basic) has a non-elemental basic attack.
- Bonus stats from affinity and trial are not accounted for as they are negligible/they do not affect the order.

## Single Unit Sub Optimizer
This section provides the details on how to use the single unit sub optimizer (which is the home page of the screen).

1. After setting up the inventory, press the large unit icon on the left and select the main to be optimized
2. The results will be shown instantly in the table.
3. Ranks 1 to 5 can be chosen to select most optimal to 5th optimal setup.

The filters available are the elements of the units.

Note: This feature can be used to find the BIS/most optimal sub units for a unit based on the inventory.

### Unit Exclusion
This feature allows the exclusion of units from single unit sub optimization.
1. Click on the Unit Exclusion button on the navbar
2. Select the units to be excluded
3. The web app will perform calculations without the units selected.

### Order Affected by Bonus Stats
Newly added feature thanks to the help of [u/dtfinch](https://www.reddit.com/user/dtfinch/), providing examples of how bonus stats could affect the optimization order. This feature can be used to account for bonus stats from weapons, trials and affinities. 

1. After choosing unit for single unit sub optimization, look at the Order Affected by Bonus Stats.
2. If Order Affected by Bonus Stats is true, it means that the next setup will be better than current setup if the bonus stats stated in 2nd setup can be met.
3. The Bonus stats required is the combined total of stats from Affinities, Trials and Weapons. (It will be Atk for Physical and Elemental Physical setup while M.ATk for Magical Setup and Recovery)


## Optimize Team
This feature is the ultimate tool for lazy players. This feature is added after the implementation of the Optimize Team (Slow) feature. It provides the best sub unit combination based on the 5 selected main units and selected criteria to optimize. 
It can be accessed via More > Optimize Team

1. Select the first unit to Optimize
2. Select the Criteria to be optimized, there are 4 criteria which are: max physical attack, max elemental physical attack and max recovery
3. Repeat Steps 1 and 2 for the 4 other units.
4. Upon completion, the results will show the optimized subs based on the chosen units and criteria
5. Press optimize another team to optimize another team.

Note: 
- The order of the units chosen should be from Main DPS to 2nd DPS ... to Healer. This ensures that the suggested sub units for the main dps will be the best.

**Removed**
```
## Optimize Team (Slow)
This was the original Optimize Team feature, however, it is complicated and not very beginner-friendly. The difference between the version above and this is there is more control and input from the user. Users are able to select the subunits to be used. Whereas the previous method does it automatically.

1. Select the first unit to optimize
2. Select the first sub unit to be used
3. Select the second sub unit to be used
4. Repeat steps 1 to 4 for the other 4 units.
5. Press optimize another team to optimize another team

Note:
- This feature requires user to know the game well enough and whether if the subsequent member will be used as a sub unit for the first unit. Followed by ordering them in the correct sequence
- This feature does not filter same unit from the unit selection
- The new optimize team feature is way better, so Optimize Team (Slow) is not advisable to be used unless you know what you're doing
```
