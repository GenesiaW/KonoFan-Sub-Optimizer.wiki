# KonoFan Sub Optimizer Wiki
Welcome to the KonoFan Sub Optimizer Wiki. The KonoFan Sub Optimizer is a web app that suggests subunits for a chosen unit based on the inventory. The primary goal of the web app is to help users, especially beginners facing the problem of not knowing which subunits to choose. The web app performs iterative calculations and provides the most optimal subunits combination.

The features of the web app will be explained in detail in this wiki. The web app is best viewed on desktop or in landscape mode on mobile.

Note: The web app is considered an upgrade compared to the original spreadsheet version as the spreadsheet version was hard to use on mobile and requires a google account. I can be contacted over at the unofficial discord channel with the handle DarkestSky. 

## Features
1. [Inventory Management](#getting-started-inventory-management)
    - Inventory is stored locally on the device's browser's localStorage
    - Inventory code system is used as a method to transfer inventory data between devices.

2. [Sub Unit Optimization](#sub-unit-optimization)
    - [Single Unit Sub Optimization](#single-unit-sub-optimizer)
    - [Team Optimization](#optimize-team)
    - [Team Optimization (Slow)](#optimize-team-slow)

3. [Settings](#settings)
    - Optimize Megumin by Super

## Getting Started (Inventory Management)
In order for the web app to suggest the correct most optimal subunits, in-game inventory must first be entered into the web app. 

The steps to input your inventory into the web app are as follows:

1. Click on the Inventory button at the top right of the web app
2. Open the game on the device/emulator and go to Menu > Gallery
3. The order of units in the Inventory in the web app will be the same as the order in the game
4. Click on the units that you do not own to deselect them. Grayed-out means that they are not owned.
5. After selecting/deselecting all the units, you are now done with the inventory management part

Some of the filters available are:
1. Owned/Not owned Units
2. Rarity filter

Note: When there are version updates, the inventory will automatically be carried over to the new version, unless browser cache/cookie and history are cleared, which will wipe the local storage.

### Import/Export Inventory
As of Ver. 2.1.0, import/export inventory has been added. To access it go to More > Import/Export Inventory.

#### Exporting Inventory
1. Click on the export inventory button and the inventory code will be copied onto your clipboard
2. Alternatively the inventory code can also be manually copied from the textbox

#### Importing Inventory
1. Paste the inventory code into the textbox and press import
2. Open the inventory to check if it has been imported correctly.

#### Importing Inventory (Sheets)
1. Start off by converting the google sheets inventory code to web app inventory code [here](https://docs.google.com/spreadsheets/d/1rtJ-A8L8CqWa370Sk_H8s8T09isFteRM7cwQ8EMI7u0/edit#gid=115397525) 
2. Paste the google sheets inventory code into cell G1 and the web app inventory code will be shown in cell G10
3. Copy the web app inventory code and follow the steps in the above 

## Sub Unit Optimization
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

### Single Unit Sub Optimizer
This section provides the details on how to use the single unit sub optimizer (which is the home page of the screen).

1. After setting up the inventory, press the large unit icon on the left and select the main to be optimized
2. The results will be shown instantly in the table.
3. Ranks 1 to 5 can be chosen to select most optimal to 5th optimal setup.

The filters available are the elements of the units.

Note: This feature can be used to find the BIS/most optimal sub units for a unit based on the inventory.

~~#### Unit Exclusion [Not Implemented yet]~~
~~This feature allows the exclusion of units from the single unit sub optimization.~~
~~1. Click on the Unit Exclusion button on the navbar~~
~~2. Select the units to be excluded~~
~~3. The web app will perform calculations without the units selected.~~

### Optimize Team
This feature is the ultimate tool for lazy players. This feature is added after the implementation of the Optimize Team (Slow) feature. It provides the best sub unit combination based on the 5 selected main units and selected criteria to optimize. 
It can be accessed via More > Optimize Team

1. Select the first unit to Optimize
2. Select the Criteria to be optimized, there are 4 criteria which are: max physical attack, max elemental physical attack and max recovery
3. Repeat Steps 1 and 2 for the 4 other units.
4. Upon completion, the results will show the optimized subs based on the chosen units and criteria
5. Press optimize another team to optimize another team.

Note: 
- The order of the units chosen should be from Main DPS to 2nd DPS ... to Healer. This ensures that the suggested sub units for the main dps will be the best.

### Optimize Team (Slow)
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

## Settings
1. Optimize Megumin by Super
- This sets the sub optimizer to optimize Megumin for super damage. 

## Changelog
This feature shows the brief changes made to the web app.(... To be continued)