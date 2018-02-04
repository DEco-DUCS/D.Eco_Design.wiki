*Sprint 4's main purpose is to complete the description page for the trees, add unique tours for an individual user, and finalize the back-end structure. Deployment is the goal by the end of the sprint.*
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

## Elaboration Class Diagram
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Elaboration/Sprint%203%20Class%20Diagram%20Elaboration.PNG)

## Elaboration Architecture
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Elaboration/Sprint%203%20Architecture.PNG)

### Sprint 3 Acceptance Plan
#### Functionality Tested
  * Splash Screen
  * Access Menu
  * 21 Tree Tour

After the completion of Sprint 3 the following functionality of the Splash Screen, Access Menu and Take 21 Tree Tour Use Cases:
  * Have a load screen that is shown until the app is fully loaded.
  * Have an access menu button that provides a drop-down menu with options to other pages like the 21 tree tour, the buildings on campus, and the location of the refurbished pieces.
  * View a map of the campus on a Google Map (Android) / MapKit (iOS)
  * Display the 21 trees on the map as points of interest.
  * Give a description for each POI on the map.
  * Have a "tour" (path) that runs through all 21 trees.