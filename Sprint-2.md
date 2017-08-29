*This system is designed to teach about the various trees, grass species, and repurposed pieces that are on the campus of Drury University. The model encompases the initial requirements, risk analysis, technology plan, and architecture for the system.*
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint1/Transition/Use%20Case%20Diagram_%20D.Eco_2.jpg)
----
## Actor Details
Actor | Description
--- | ---
User | A User is a person who uses the app to explore Drury’s buildings, grasses, and trees, and relocated pieces.
D.Eco Admin | A D.Eco admin is a person who can manage (add, delete) the building, grass, and tree information.
---

## Use Case Details
Use Case | Description
--- | ---
Access Menu | A *User* can select which tour they want to take (tree, repurposed pieces, grass or building).
Take 21 Tree Tour | A *User* views trees on map and is able to see their current location. In addition, they can click on specific trees. (Subcase of Access Menu)
View Specific Trees on Campus | A *User* sees specific 
Read About Trees | A *User* reads detailed information (species, paragraph about, in honor of person, and pictures) about the specific tree clicked. (Subcase of Take 21 Tree Tour)
Search Trees Species | A *User* uses a search bar to look for specific species on Drury’s campus. (Subcase of Take 21 Tree Tour)
Manage Trees | A *D.Eco Admin* adds, deletes, or edits information about trees.
---
## Technology Plan
**Technology** | **Experience Rating**
--- | ---
**Phone App technologies** | 
IOS | Tutorial
Android | none
**Map Technologies** | 
Google Maps | Tutorial
OpenLayers | none 
OpenStreetMap | none
**Application & Web Development** | 
Java | Small Scale
Swift | Tutorial
HTML 5 | Small Scale
Javascript | Tutorial
*Database Construction** | 
MySQL | Small Scale
---

## Risk Analysis
Risk | Mitigation
-----|-----------
No experience with IOS development | Schedule time and work through tutorials
No experience with Android development | Schedule time and work through tutorials
Limited experience with app development | Schedule time and work through tutorials
Team member conflicting schedules | Plan meetings far in advance
No experience accessing GPS in mobile apps | Schedule time to learn and work through tutorials
Limited information on expected product | Walk-throughs with end users
Limited time to finish product | Manage time efficiently
---

## Effort Esitmate **CHANGE ALL VALUES**
**Screen/Report** | **Complexity** | **Obj Points** | **Notes** 
------------------|----------------|----------------|-------------------
Access Menu | 1 | 1 | Simple drop down with text tabs.
Take 21 Tree Tour | 2 | 2 | Screen will be constructed by Drury's location and individual location from the data source.
**Subscreen** | | | 
Read About Trees | 1 | 1 | Simple text with some images on screen.
Search Tree Species | 2 | 2 | Simple search bar that accesses data source.
View Specific Trees on Campus | 1 | 1 | Filter specified tree request from search bar, and access data source.
**Subscreen** | | | 
Manage Trees | 1 | 3 | Simple screen and access to the database.
Screen Total | | 10 | Total object points for screen.
**3GL Modules** | | | 
Map Modules | 1@10 | 10 | Module requiring scripting against a map API (only for tree tour for current sprint).
GPS Tour | 1@10 | 10 | Module to find individual location with GPS.
Server Modules | 1@10 | 10 | Data server for all 4 Map Modules.
3GL Total | | 40 | Total object points for 3GL Module.
Total Object Points | | 50 | Total object points for the project.
---

## Effort Estimate Assumptions **CHANGE ALL VALUES**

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

## Initial Architecture **CHANGE IMAGE**

![Initial Architecture](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/System%20Inception/intial_arch.png)
