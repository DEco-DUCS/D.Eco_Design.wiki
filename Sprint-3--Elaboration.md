**This system is designed to teach about the various trees, grass species, and re purposed pieces that are on the campus of Drury University. The model encompass the initial requirements, risk analysis, technology plan, and architecture for the system.**
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Inception/Sprint3UseCase.png)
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

## Elaboration Class Diagram
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint2/Elaboration/Sprint2ElaborationClassDiagram.png)

## Elaboration Architecture
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint2/Elaboration/Sprint2Arch.png)

### Sprint 3 Acceptance Plan
#### Functionality Tested
  * View campus
  * Take 21 Tree Tour (probably only 3 or so trees not 21 yet)
After the completion of Sprint 3 the following functionality of the Splash Screen, Access Menu and Take 21 Tree Tour Use Cases:
  * Have a load screen that is shown until the app is fully loaded.
  * Have an access menu button that provides a drop-down menu with options to other pages like the 21 tree tour, the buildings on campus, and the location of the refurbished pieces.
  * View a map of the campus on a Google Map (Android) / MapKit (iOS)
  * Display the 21 trees on the map as points of interest.
  * Give a description for each POI on the map.
  * Have a "tour" (path) that runs through all 21 trees.