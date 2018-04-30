*Sprint 4's main purpose is to complete the description page for the trees, add unique tours for an individual user, and finalize the back-end structure. Deployment is the goal by the end of the sprint.*
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint4/Construction/Sprint4UseCase.png)
----

## Actor Details
Actor | Description
--- | ---
User | A User is a person who uses the app to explore Drury’s trees on campus.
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
Manage Trees | An *Admin* can manipulate date in the database for the trees.
Delete Tree | An *Admin* can all information for one tree.
Edit Tree | An *Admin* can edit an field (common name, scientific name, description, image, 21 tree tour) for a given tree.
Add Tree | An *Admin* can add an entirely new tree to the database with all given fields.
Add Image | An *Admin* can add an optional image to a a tree from the edit or add tree page.
---

## Elaboration Class Diagram
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Elaboration/Sprint%203%20Class%20Diagram%20Elaboration.PNG)

## Elaboration Architecture

### iOS
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint4/Construction/Sprint4Architecture.png)

### Andriod
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint4/Elaboration/Sprint4ElaborationClassDiagram.png)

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