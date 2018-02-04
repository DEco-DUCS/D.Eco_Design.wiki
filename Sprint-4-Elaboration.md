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

### Sprint 4 Acceptance Plan
#### Functionality Tested
  * Main Menu
  * Admin Page with back-end data
  * Description Page for 21 Trees (name, species, description, image)
  * Lists - 21 Trees, Tree Species, and Memorial Trees
  * Varying routes from list menu

After the completion of Sprint 4 the following functionality of above will be completed:
  * Menu to choose between the 21 Trees Tour or the list view for 21 tree, tree species, or memorial trees.
  * A description page from the 21 Tree Tour annotation points that has the name, scientific name, description, and image for the specific tree.
  * A list view that can switch between the list of 21 trees, tree species, or trees that are memorials.
  * From the list view, a user can click on a specific item and see the description for that specific tree.
  * From the list view, a user can create their own tour, selecting desired trees from one of the lists.
  * From the create your own tour view, a route from the user's location is made.
  * Data base structured with joining tables.
  * A server folder to upload images into.
  * Documentation ready for deployment and maintenance.