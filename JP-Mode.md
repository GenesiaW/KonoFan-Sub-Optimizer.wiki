This section will contain the instructions required to change the sub optimizer to contain units from Japan server.

The data of the units are accurate as of 25 February 2022

Note:

1. This step needs to be done whenever there's an update made to the global version.
2. Global Inventory will be wiped, so save a copy of your existing inventory code via More > Export/Import Inventory

Steps:
1. Backup current global inventory via More > Export/import Inventory and export
2. Press Ctrl + Shift + I to open developers tool of chrome
3. Navigate to the Application tab
4. Click on "https://konofan-sub-optimizer.vercel.app/" under Local Storage
5. Go to this [link](https://raw.githubusercontent.com/wiki/GenesiaW/KonoFan-Sub-Optimizer/jp.txt)
6. Copy all the content from step 5
7. Double click on [{"uid"...}] for the value of the key "konofan-optimizer.inv"
8. Replace the value with the content from Step 6
9. Refresh the page and you should be able to access the Japan server units now

