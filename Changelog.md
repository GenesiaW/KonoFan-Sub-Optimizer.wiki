This section covers the changes that have been made to the web app over the various versions.

## Version 3.4.2
- Changed default behaviour of inventory when new units are added. (New Units are now set to "not owned")

## Version 3.4.1
- Toggle New Year Units to available
- Fixed some minor typo

## Version 3.3.0
- Added Filter Units By Name or Trait
- For Collab Units, search by their same face sub unit name. Example: Search Megumin for Rem and search Aqua for Emilia
- Added stats of all units found in Global version using the [datamine wiki](https://konofan-wiki.web.app/). They will be toggled when they are available in the game.

## Version 3.2.0
- Added "Order Affected by Bonus Stats check"
- If Order Affected by Bonus Stats is true, the next setup will be better than the current setup if the bonus stats stated in the next setup can be met. 
- The bonus stats required is the combined total from Trials, Affinities and Weapon. (Atk for Physical and Elemental Physical setup, while M.Atk for Magical and Recovery)

Note: Huge thanks to [u/dtfinch](https://www.reddit.com/user/dtfinch/) for providing an example that allowed me to perform the calculations required.

## Version 3.1.0
- Toggled Theater Units

## Version 3.0.0
- Added Team Builder
- Added sort feature to single sub optimizer, optimize team and team builder
- Removed Optimize Team (slow)
- Privacy Policy changes
- Changed Google Analytics tracking to be on by default. Press decline on the banner or toggle it off in settings.

Note: This marks the final feature update for the sub optimizer. Future updates will only be bug fixes and unit update. Unless feedbacks/feature suggestions are made.

## Version 2.3.2
- Added "New Unit" Filter to inventory.
- Added Contact to dropdown menu.
- Added equations and formulas used to wiki
- ~Disabled Google Analytics until the implementation of Google Analytics~
- ~Added Consent Button for Google Analytics. By Default tracking is disabled~


## Version 2.3.0
- Added traits of units to all table of results
- Added Unit Exclusion, allowing exclusion of units, however, it may be slow on lower specs devices 
(Decided to rush it as analytics revealed that majority of the users use single unit optimization instead of optimize team)
- Added Toggle to Optimize all units by Super Element (Realized that OG Wiz > PJ Wiz, as it is an increase of about 145.3 super damage in return of 7 less damage on all skills)
- Added Toggle to optimize all units by Super V2 Element (Not Released in Global Yet)
- Fixed Bug where Fire subs will be used on Rem when Optimize Megumin based on Super is turned on

## Version 2.2.1
- Added Toggle to Optimize Megumin based on Super Element
- Added Performance Tracking of web app (Through Google Analytics)
- Added privacy policy

## Version 2.1.0
- Added Optimize Team, allows optimization of team by selecting main unit followed by criteria to optimize by
- Renamed optimize team of ver 2.0.0 to optimize team (slow)
- Added Import/Export Inventory system
- Added Guide which links to this wiki
- Added Version Number to navbar
- Removed Import Inventory(sheets), sheets user will need to convert their inventory code to the web app version

## Version 2.0.0
- Added stats of the 4 Xmas units
- Added optimize team to enable optimization of 5 Units at once
- Added changelog for documenting changes in web app
- Added Rank Selection for optimal setup. This enables the selection of best setup to 5th best setup
- Added Rarity Filter to Inventory for easier management
- Added dropdown menu to navbar to reduce clutter
- Shifted Import Inventory (Sheets) into navbar

## Version 1.0.2
- Fix crash when 2★ Cecily (Priest) is picked. Bug was due to an extra space in her element in database

## Version 1.0.1
- Initial Release of Web App
- Inventory Management
- Importing of Inventory from Sheets version
- Single Unit Sub Optimization
- Added stats of units for comparison of bulk vs damage