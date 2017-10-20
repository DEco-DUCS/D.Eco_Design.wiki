*This system is designed to teach about the various trees, grass species, and re purposed pieces that are on the campus of Drury University. The model encompass the initial requirements, risk analysis, technology plan, and architecture for the system.*
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Inception/Sprint3UseCaseOriginal.png)
----
## Actor Details
Actor | Description
--- | ---
User | A User is a person who uses the app to explore Drury’s buildings, grasses, and trees, and relocated pieces.
---

## Use Case Details
Use Case | Description
--- | ---
Splash Screen | The screen the *User* sees while the application is loading in the background.
View Map | A *User* views trees on map and is able to see their current location. In addition, they can click on specific trees. 
View/Read about Specific Trees | A *User* clicks on annotation point and sees a specific trees and it's details
Access Menu | A *User* uses an access menu bar to select 21 tree tour, building tour, or refurbished pieces tour.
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
Javascript | Small Scale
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
Splash Screen | The screen the *User* sees while the application is loading in the background.
View Map | A *User* views trees on map and is able to see their current location. In addition, they can click on specific trees. 
View/Read about Specific Trees | A *User* clicks on annotation point and sees a specific trees and it's details
Access Menu | A *User* uses an access menu bar to select 21 tree tour, building tour, or refurbished pieces tour.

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
Total Object Points | | 40 | Total object points for the project.
---

## Effort Estimate Assumptions

+ Productivity (PROD)
  * PROD estimate is very low (5)
  * PROD = 50 NOP / 10 person months
  * PM = 8hr x 1 week x 4 weeks
  * Justification: students
+ Some code reuse is anticipated so adjusted effort = NOP
  * NOP = (50 Obj pts x (100-0.1)) / 100 = 49.95
+ Effort Estimate in person months (PM) (PM = 32)
  * Effort(PM) = 50/5 = 10 person months
+ Effort in Calendar Schedule
  * Fisal @ 12 hours per week
  * Kylie @ 12 hours per week
  * Cory @ 12 hours per week
  * Morgan @ 12 hours per week
  * Cyler @ 12 hours per week
  * 240 hours (60x4) per month on the project
  * 2 months - (48 hours/PM x 10 PM)/240 hours/month
     *((12 hours/week x 4 weeks/month) x (10 person months)) / (240 hours/month) 
----------------------------------------------------------------------------------

## Initial Architecture

![Initial Architecture](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/System%20Inception/intial_arch.png)
