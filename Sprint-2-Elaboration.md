*Sprint 2 is designed to create a system that performs application's basic functionality. It focuses on getting the backend configured, pull the 21 trees from the database, and populate the map interface with annotation points.*
----
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint2/Elaboration/Sprint2UseCase2Completion.png)
----
## Actor Details
Actor | Description
--- | ---
Drury User | A *Drury User* is a person who uses the app to explore Drury’s buildings, grasses, and trees, and relocated pieces.
Admin | An *Admin* is a person who can manage (add, edit, delete) the building, grass, and tree information.
---

## Use Case Details
Use Case | Description
--- | ---
View Map | A *Drury User* can view a map centered on Drury's location, showing the user's current location.
View 500 Trees | The only functionality from the 500 Trees view functionality.
Manage Trees | An *Admin* views the tree data from the database.
---
## Elaboration Class Diagram
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint2/Elaboration/Sprint2ElaborationClassDiagram.png)

## Elaboration Architecture
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint2/Elaboration/Sprint2Arch.png)


### Sprint 2 Acceptance Plan
#### Functionality Tested
  * View map
  * View specific trees on campus

After the completion of Sprint 2 the following functionality of the View Map and View Specific Trees on Campus Use Cases:
  * View a map of the campus on a Google Map.
  * Pull data from database.
  * Display the 21 trees on the map as points of interest.
  * Give a description for each POI on the map.
  * The app will run on an Apple phone and Android phone.