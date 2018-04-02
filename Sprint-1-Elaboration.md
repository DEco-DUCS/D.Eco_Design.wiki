*Sprint 1 is designed to create a system that performs application's basic functionality. It focuses on getting a sample 21 tree tour to appear on the map with points of interest and the user's GPS location.*
----
# **Requirements**
### Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint1/Inception/Sprint1UseCase.png)
### Actor Details
Actor | Description
--- | ---
Drury User | A *Drury User* is a person who uses the app to take a tree tour on campus.
### Use Case Details
Use Case | Description
--- | ---
View Map | A *Drury User* looks at the campus map, which displays the user's current GPS location and the option to take the 21 Tree Tour.
21 Tree Tour | A *Drury User* views trees on map and is able to see their current location. In addition, they can click on specific trees.
Read About Trees | A *Drury User* reads detailed information (species, paragraph about, in honor of person, and pictures) about the specific tree clicked during the 21 Tree Tour.
# **Design**
### Elaboration Class Diagram
![Elaboration Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint1/Elaboration/ElaborationclassDG.png)
---
### Elaboration Architecture
![Elaboration Architecture](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint1/Elaboration/Elaboration%20Architecture.png)
### Sprint 1 Acceptance Plan
#### Functionality Tested
  * View campus
  * Take 21 Tree Tour (probably only 3 or so trees not 21 yet)
After the completion of Sprint 1 the following functionality of the View campus and Take 21 Tree Tour Use Cases:
  * View a map of the campus on a Google Map.
  * Display the 21 trees on the map as points of interest.
  * Give a description for each POI on the map.
  * The app will run on an Apple phone, using at least IOS 10.1.
#### Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. For purposes of the test, we will be a small number of trees. Most of the functionalities can be verified by visual inspection. Tapping a POI will display the correct description of the tree.