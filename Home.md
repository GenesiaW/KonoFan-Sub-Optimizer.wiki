# KonoFan Sub Optimizer Wiki
Welcome to the KonoFan Sub Optimizer Wiki. The KonoFan Sub Optimizer is a web app that suggests subunits for a chosen unit based on the inventory. The primary goal of the web app is to help users, especially beginners facing the problem of not knowing which subunits to choose. The web app performs iterative calculations and provides the most optimal subunits combination.

The features of the web app will be explained in detail in this wiki.

Note: The web app is considered an upgrade compared to the original spreadsheet version as the spreadsheet version was hard to use on mobile and requires a google account. I can be contacted over at the unofficial discord channel with the handle DarkestSky. 

## Features
1. [Inventory Management](#getting-started-inventory-management)
    - Inventory is stored locally on the device's browser's localStorage
    - Inventory code system is used as a method to transfer inventory data between devices.

2. [Sub Unit Optimization](#sub-optimizer)
    - [Single Unit Sub Optimization](#single-unit-sub-optimizer)
    - [Team Optimization](#optimize-team)
    - [Team Optimization (Slow)](#optimize-team-slow)

## Getting Started (Inventory Management)
In order for the web app to suggest the correct most optimal subunits, in0game inventory must first be entered into the web app. The steps to input your inventory into the web app are as follows:

1. Click on the Inventory button at the top right of the web app
2. Open the game on the device/emulator and go to Menu > Gallery
3. The order of units in the Inventory in the web app will be the same as the order in the game
4. Click on the units that you do not own to deselect them. Grayed-out means that they are not owned.
5. After selecting/deselecting all the units, you are now done with the inventory management part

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

## Sub Sub Unit Optimization
Starting off at the homepage, there is a table on the right which shows the results for single unit sub optimization. The are 4 categories listed are:

1. Max Physical Attack
2. Max Elemental Physical Attack
3. Max Magical Attack
4. Max Recovery

Underneath the headings are the sub units combination which will provide the maximum value for each category listed above. On the left there is a Rank 1 to Rank 5 selector. The rank selector allows for the selection of the most optimal Sub Unit combination (Rank 1) to the 5th optimal setup (Rank 5).

Note: The values calculated and ranked are the raw unmitigated damage. 

### Single Unit Sub Optimizer
This section provides the details on how to use the single unit sub optimizer (which is the home page of the screen).

1. After setting up the inventory, press the large unit icon on the left and select the main to be optimized
2. The results will be shown instantly in the table.
3. Ranks 1 to 5 can be chosen to select most optimal to 5th optimal setup.

#### Unit Exclusion
This feature allows the exclusion of units from the single unit sub optimization.
1. Click on the Unit Exclusion button on the navbar
2. Select the units to be excluded
3. The web 

### Optimize Team
This feature is the ultimate tool for the lazy players. It provides the best sub unit combination


### Optimize Team (Slow)