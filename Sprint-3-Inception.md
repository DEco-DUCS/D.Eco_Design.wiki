*Sprint 3 focuses on the back-end structure, admin page, and getting the 500 tree tour and 21 tree tour working correctly and efficiently.*
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Inception/Sprint3UseCase2.png)
----
## Actor Details
Actor | Description
--- | ---
Drury User | A *Drury User* is a person who uses the app to explore Drury’s trees on campus.
Admin | An *Admin* is a person who can manage (add, edit, delete) the building, grass, and tree information.
---

## Use Case Details
Use Case | Description
--- | ---
View Map | A *Drury User* can view a map centered on Drury's location, showing the user's current location.
500 Trees | A *Drury User* can view the 500+ tree annotation points on the View Map view.
21 Trees | A *Drury User* can view the specific 21 trees on the View Map view.
View 500 Trees | The functionality from the 500 Trees view that simply shows the 500 annotation points.
View Tree Description | The functionality from the 500 Trees view that shows the description page for a given annotation point.
Take 21 Tree Tour | The functionality from the 21 Tree view that allows the *Drury User* to have the shortest path to all 21 trees given the user's current location.
View 21 Trees | The functionality from the 21 Tree view that simply shows the annotation points.
Manage Trees | An *Admin* views the tree data from the database.
Delete Tree | An *Admin* can delete all information from the database for a single tree.
Edit Tree | An *Admin* can edit tree information, including the latitude, longitude, scientific name, common name,  description, or tree tour boolean.
Add Tree | An *Admin* can add one tree, the information includes the latitude, longitude, scientific name, common name,  description, and tree tour boolean.
---
## Technology Plan
**Technology** | **Experience Rating**
--- | ---
**Phone App technologies** | 
IOS | Small Scale
Android | Small Scale
**Map Technologies** | 
Google Maps | Small Scale
MapKit | Small Scale
**Application & Web Development** | 
Java | Small Scale
Swift | Small Scale
HTML 5 | Small Scale
PHP | Small Scale
*Database Construction** | 
MySQL | Small Scale
---

## Risk Analysis
Risk | Mitigation
-----|-----------
Dealing with different views for menu | Research and test
Team member conflicting schedules | Plan meetings far in advance
Breadth Depth Search for tour | Research and test
Limited time to finish product | Manage time efficiently
---

## Effort Estimate 
**Screen/Report** | **Complexity** | **Obj Points** | **Notes** 
------------------|----------------|----------------|-------------------
Splash Screen | 1 | 1 | Simple load screen
View Map | 0 | 0 | Map with annotation points is done.
View/Read Specific Trees | 0 | 0 | Text for annotation points connected to database is done.
**Subscreen** | | | 
Access Menu | 3 | 2 | Drop down button with options to tree tour or original campus map.
Tree Tour | 3 | 1 | Path across all trees, connecting the closest trees to each other.
Screen Total | | 4 | Total object points for screen.
**3GL Modules** | | | 
Server Modules | 1@10 | 10 | Data server for all 4 Map Modules.
3GL Total | | 10 | Total object points for 3GL Module.
Total Object Points | | 14 | Total object points for the project.
---

## Effort Estimate Assumptions EDIT

+ Productivity (PROD)
  * PROD estimate is very low (5)
  * PROD = 14 NOP / 2.8 person months
  * PM = 8hr x 1 week x 4 weeks
  * Justification: students
+ Some code reuse is anticipated so adjusted effort = NOP
  * NOP = (14 Obj pts x (100-0.1)) / 100 = 13.986
+ Effort Estimate in person months (PM) (PM = 32)
  * Effort(PM) = 14/5 = 2.8 person months
+ Effort in Calendar Schedule
  * Fisal @ 12 hours per week
  * Kylie @ 12 hours per week
  * Cory @ 12 hours per week
  * Morgan @ 12 hours per week
  * Cyler @ 12 hours per week
  * 240 hours (60x4) per month on the project
  * 0.56 months - (48 hours/PM x 10 PM)/240 hours/month
     *((12 hours/week x 4 weeks/month) x (2.8 person months)) / (240 hours/month) 
----------------------------------------------------------------------------------

## Initial Architecture

![Initial Architecture](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint2/Transition/Sprint2Arch.png)
