*This system is designed to teach about the various trees, grass species, and re purposed pieces that are on the campus of Drury University. The model encompass the initial requirements, risk analysis, technology plan, and architecture for the system.*
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint4/Inception/Sprint4UseCase.png)
----
## Actor Details
Actor | Description
--- | ---
Drury User | A Drury User is a person who uses the app to explore Drury’s Trees.
---

## Use Case Details
Use Case | Description
--- | ---
Splash Screen | The screen the *User* sees while the application is loading in the background.
Main Map | A *Drury User* views a map with the 500 trees on campus.
Menu | A *Drury User* clicks the Menu on the Main Map page that allows the *Drury User* to select the 21 Tree Tour or the different Lists.
21 Trees | A *Drury User* views the 21 Trees on campus and can take a tour of the shortest route between trees based on their current location.
Description | When one annotation from the 21 Tree Tour is clicked, a *Drury User* can read the common name, the scientific name, the description, and view a photo for the current tree.
Lists | A list of options for different tours / descriptions: 21 trees, species, and memorials.
21 Trees | The starting page for lists, the *Drury User* can see the list of all 21 tree names.
Tree Species | The list of all the different species represented on campus.
Tree Memorials | The list of all the trees that are memorials.
Specific Description | The *Drury User* can read about one tree's / one species' description, including the common name, scientific name, species, description, and photo.
Single Route | Find the route to the specific tree from the *Drury User's* current location
Create Tour | The *Drury User* can create a unique tour for selected trees from 21 Trees, Tree Species, OR Tree memorial.
Create Tour Route | The shortest route on the map to view all selected trees.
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
Splash Screen | 1 | 1 | Simple load screen
Main Map | 1 | 1 | Renders the 500 annotation points on a map
Menu | 3 | 2 | Drop down menu to select other map views
**Subscreen** | | | 
21 Trees | 1 | 1 | Renders 21 Trees with annotation points and closest route from current location
Description | 1 | 0 | Pulls information from database and displays on screen for specific annotation point
Lists | 3 | 3 | Menu to select 3 different functionalities for displaying trees
21 Trees | 1 | 2 | List of 21 Trees where the user can select a specific one to view
Trees Species | 1 | 2 | List of different tree species on campus where the user can click on a specific one to view
Tree Memorials | 1 | 2 | List of different trees that are memorials that a user can click on to view
Specific Description | 1 | 1 | Like description, give information of a specific tree or species, including names, species, description, and a photo
Single Route | 1 | 0 | A route from the user's current location to the specified tree is created
Create Tour | 3 | 1 | The User can select multiple trees from the 21 Trees, Trees species, OR Tree Memorials to view
Create Tour Route | 1 | 0 | The route for the specific trees is created starting from the user's current location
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
