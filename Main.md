The main page includes all the functionalities of the DLP platform. This page was thought to be able to make all operations and management without change to other pages.

![Main page](https://github.com/xavics/DLP/blob/master/wiki_assets/main_1.png)

In this page we found four elements:

1. [Navigation bar](#navigation-bar)
2. [Map](#map)
3. [Logistic Center menu](#logistic-center-menu)
4. [Configuration menu](#configuration-menu)


![Main page with all elements](https://github.com/xavics/DLP/blob/master/wiki_assets/main_2.png)

# Navigation bar

![Navigation bar](https://github.com/xavics/DLP/blob/master/wiki_assets/main_bar.png)

Element that links all elements in the platform. The buttons are explained from left to right.

1. List Icon: Toggle Logistic center menu.
2. Search City in database: You have to click the city of the drop-down.
3. Drone Logistic Platform: returns to the welcome page.
4. Configuration: Toggle Configuration menu.

# Map

Central part of the platform. Here you can see all the Drop points and Logistic centers of the selected city.

Actions:
* You can click on a Logistic Center Icon to toggle the Logistic Center Menu with the Logistic Center active.
* You can click a Drop Point to toggle the Logistic Center menu and open the Drop points tab with the position of the pressed Drop point.
* When you moves the map near a city that is in the database, the map will load all the information of this near city.
* While editing/creating a object that needs latitude/longitude, you will have the option to click on the map and get the lat/lng of the click position.

# Logistic center menu

Management element of the platform. Here you can View/Create/Update/Delete Logistic Centers, Drop points, Drones, send packages and view the status of the delivers.

![Main view Lc Menu](https://github.com/xavics/DLP/blob/master/wiki_assets/lc_panel.png)

From here we can access to all the information of a Logistic Center or create a new one.

## Logistic Center

![View Logistic Center](https://github.com/xavics/DLP/blob/master/wiki_assets/lc_panel_1_view.png)

This is the view of a Logistic center, here we found all the information of the Logistic Center.
At the top there are four tabs: Logistic Center(the one selected), Drone, Drop Point, Deliveries.
We can update and delete the Logistic center.
Alert in case of delete, all data related with the Logistic Center will be deleted to.

### Drone

![View Drones](https://github.com/xavics/DLP/blob/master/wiki_assets/lc_panel_drones.png)

Here you can found all the drones in the Logistic center selected.
With the first option you can create a new drone.
Search a drone by his id number.
Update/Delete an existent drone.

### Drop Point

![View Drop points](https://github.com/xavics/DLP/blob/master/wiki_assets/lc_panel_dp.png)

Here you can found all the drop points in the Logistic center selected.
With the first option you can create a new drop point.
Search a Drop Point by all his fields. (description, id, name...)
Update/Delete an existent drop point.
**You can create a new package with destination a drop point**

### Delivers

![Delivers visualization](https://github.com/xavics/DLP/blob/master/wiki_assets/delivers.png)

If there aren't any delivers you won't see anything in this tab.
This tab shows the delivers in real time: the actual steps/total steps of a transport.

## Create Logistic Center

![Create Logistic Center](https://github.com/xavics/DLP/blob/master/wiki_assets/lc_panel_create.png)

This is a form to create a new Logistic center.

**Select** button enables the user to click the map and get automatically the latitude/longitude where the click has been done.

The forms are very similar between them.


# Configuration menu

![Main page with all elements](https://github.com/xavics/DLP/blob/master/wiki_assets/config_panel.png)

Configurations:

1. Language: You can select language, at the moment English/Spanish.

**KML Administration**

2. Refresh: this option deletes all kml in Liquid Galaxy master(Logos not included), this kml will be refreshed.

3. Override Weather: This checkbox enables/disables the weather restriction of the city, in order to allow demo in bad weather days.

**Weather**

3. Refresh Weather: Weather is updated every 15 minutes, but if you need a manual update you can use this button.

**Tour**

Tour is a kml that makes a 360 grade turn around the city selected. This tour have to be play/paused from here.

4. Play tour: Always begin from the same place
5. Stop tour: Stops the tour

**Demonstration**

6. Demonstration: Creates few packets to check the functionality of the platform and the visualization on the Liquid Galaxy.

**Flying Max Altitude**

7. Update flying max altitude: With this input you can change the altitude where drones will be flying on this city.
 