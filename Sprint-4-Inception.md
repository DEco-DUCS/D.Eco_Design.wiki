*Sprint 4's main purpose is to complete the description page for the trees, add unique tours for an individual user, and finalize the back-end structure. Deployment is the goal by the end of the sprint.*
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint4/Inception/Sprint4UseCaseOrignial.png)
----
## Actor Details
Actor | Description
--- | ---
User | A User is a person who uses the app to explore Drury’s buildings, grasses, and trees, and relocated pieces.
Admin | An Admin is a person who can manage the database information.
---
## Use Case Details
Use Case | Description
--- | ---
View Map | A *User* views the a map of Drury's campus with tree annotation points.
500 Trees | 500+ tree functionality
21 Trees | 21 tree functionality
View 500 Trees | A *User* can view the map with 500+ annotation points for all the trees.
View 12 Trees | A *User* can view the map with 21 specific trees documented on Drury's campus.
Take Single Tree Route | A *User* can take the closest route from the *User's* current location to the specific tree annotation.
Take 21 Tree Tour | A *User* can take the shortest route to all 21 trees given the *User's* current location.
View Tree Description | A *User* can view the description page from a given annotation point, seeing the common name, scientific name, description, and an image for the tree.
List View | A *Drury User* can view differently filtered lists of trees.
Tree Species List | The list view that allows the *Drury User* to click on any of the different species on campus and see the list of trees that exist.
21 Tree Tour | The list view that shows only the 21 trees on the tour.
Memorial Trees List | The list view that filters a list of the memorial trees on campus.
View Tree Description | Any of the trees on the list view can show the description page for that unique tree.
Create Unique Tour | From any list view, a *Drury User* can select certain trees to take a tour of.
Single Route | From any list view, a *Drury User* can select one tree to go to.
Manage Trees | An *Admin* can manipulate date in the database for the trees.
Delete Tree | An *Admin* can all information for one tree.
Edit Tree | An *Admin* can edit an field (common name, scientific name, description, image, 21 tree tour) for a given tree.
Add Tree | An *Admin* can add an entirely new tree to the database with all given fields.
Add Image | An *Admin* can add an optional image to a a tree from the edit or add tree page.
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
Storing/Retrieving photos from database | Research and test
Limited time to finish product | Manage time efficiently
---

## Effort Estimate 
**Screen/Report** | **Complexity** | **Obj Points** | **Notes** 
------------------|----------------|----------------|-------------------
View Map | 1 | 3 | Map of Drury's campus
500 Trees | 1 | 0 | All tree functionality
21 Trees | 1 | 0 | 21 tree functionality
List View | 1 | 3 | List view of various tree filters
**Subscreen** | | | 
View 500 Trees | 1 | 1 | All tree annotation points
Take Single Tree Tour | 1 | 0 | Calculated route from current location to single tree
View Tree Description | 1 | 0 | Description page for single tree, including common name, scientific name, description, and image of tree
View 21 Trees | 1 | 1 | 21 tree annotation points
21 Tree Tour | 1 | 0 | Calculated shortest route from current location to all 21 trees
Tree Species List | 1 | 2 | Filtered list of only tree species
21 Trees List | 1 | 2 | Filtered list of only 21 tree names
Memorial Trees List | 1 | 2 | Filtered list of trees that are memorial trees
View Tree Description | 0 | 1 | Description page for single tree, including common name, scientific name, description, and image of tree
Create Unique Tour | 2 | 1 | Select certain trees from the different lists, and take the shortest tour from your current location to all the trees selected
Single Route | 0 | 0 | Route from current location to single selected tree

Screen Total | | 16 | Total object points for screen.
**3GL Modules** | | | 
Server Modules | 2@10 | 20 | Amazon Web Services and MapKit/Google Maps
3GL Total | | 10 | Total object points for 3GL Module.
Total Object Points | | 26 | Total object points for the project.
---

## Effort Estimate Assumptions

+ Productivity (PROD)
  * PROD estimate is very low (5)
  * PROD = 10 NOP / 2.5 person months
  * PM = 8hr x 1 week x 4 weeks
  * Justification: students
+ Some code reuse is anticipated so adjusted effort = NOP
  * NOP = (10 Obj pts x (100-0.1)) / 100 = 9.99
+ Effort Estimate in person months (PM) (PM = 32)
  * Effort(PM) = 10/4 = 2.5 person months
+ Effort in Calendar Schedule
  * Fisal @ 12 hours per week
  * Kylie @ 12 hours per week
  * Cory @ 12 hours per week
  * Morgan @ 12 hours per week
  * 192 hours (48x4) per month on the project
  * 0.625 months - (48 hours/PM x 2.5 PM)/192 hours/month
     *((12 hours/week x 4 weeks/month) x (2.5 person months)) / (192 hours/month) 
----------------------------------------------------------------------------------

## Initial Architecture

![Initial Architecture](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Elaboration/Sprint%203%20Architecture.PNG)
