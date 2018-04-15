*Sprint 3 focuses on the back-end structure, admin page, and getting the 500 tree tour and 21 tree tour working correctly and efficiently.*
---
# Requirements
## Use Case Model
![Use Case Model](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Inception/Sprint3UseCase2.png)
----

## Actor Details
Actor | Description
--- | ---
Drury User | A *Drury User* is a person who uses the app to explore Drury’s trees on campus.
Admin | An *Admin* is a person who can manage (add, edit, delete) the building, grass, and tree information.
---

## Use Case Details
Use Case | Description
--- | ---
View Map | A *Drury User* can view a map centered on Drury's location, showing the user's current location.
500 Trees | A *Drury User* can view the 500+ tree annotation points on the View Map view.
21 Trees | A *Drury User* can view the specific 21 trees on the View Map view.
View 500 Trees | The functionality from the 500 Trees view that simply shows the 500 annotation points.
View Tree Description | The functionality from the 500 Trees view that shows the description page for a given annotation point.
Take 21 Tree Tour | The functionality from the 21 Tree view that allows the *Drury User* to have the shortest path to all 21 trees given the user's current location.
View 21 Trees | The functionality from the 21 Tree view that simply shows the annotation points.
Manage Trees | An *Admin* views the tree data from the database.
Delete Tree | An *Admin* can delete all information from the database for a single tree.
Edit Tree | An *Admin* can edit tree information, including the latitude, longitude, scientific name, common name,  description, or tree tour boolean.
Add Tree | An *Admin* can add one tree, the information includes the latitude, longitude, scientific name, common name,  description, and tree tour boolean.
---
# **Design**

### Class Design Diagram CHANGE
![Class Diagram](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Sprint%203%20Construction%20Class%20Diagram.png)

### User Interface
## Android
### Splash Screen
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture6.png)
### Trees Map
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture1.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture2.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture3.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture4.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture5.png)
### 21 Tree Tour
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture7.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture8.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture9.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture11.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Picture12.png)
## iOS
### Splash Screen
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/iOS_1.png)
### Tree Map
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/iOS_2.png)
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/iOS_3.png)
### 21 Tree Tour
![User Interface Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/iOS_4.png)

### Data Design
![Data Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Construction/Sprint%203%20Data%20Design.PNG)

### Component and Deployment Design
![Component and Deployment Design](https://github.com/DEco-DUCS/D.Eco_Design/blob/master/Sprint3/Elaboration/Sprint%203%20Architecture.PNG)