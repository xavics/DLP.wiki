1. [City](#city)
2. [Logistic Center](#logistic-center)
3. [Drop Point](#drop-point)
4. [Drone](#drone)
5. [Transport](#transport)
6. [Style Url](#style-url)
7. [Defined Style](#defined-style)
8. [Layout](#layout)

# City

DLP is a project for multiples cities. This model represents a city that have a latitude, longitude and altitude.
It have the maximum flying altitude needed for the drones to evade the buildings, and for last a place_id that is extracted from google maps places.

# Logistic Center

Base model of DLP, a Logistic center is the the place where packages arrive and the responsible to deliver them.
It have associated Drop Points, Drones and Transports. 

Every Logistic center is composed by a name, address, description, latitude, longitude, altitude, it's defined style and the city where it can be found.

# Drop Point

Every Drop Point represents a place where a package can be send. In a real situation Drop Points will be the customer address of the Shipping agency.

Drop Point  is composed by name, description, latitude, longitude, altitude and the Logistic Center to which it belongs.

# Drone

Drones are the responsible to deliver the packages that arrive to Logistic Center to the corresponding Drop Point.

Drone is composed by model(a string not another class), plate, style url and the Logistic Center to which it belongs.

Drone has a status that can be:

* Delivering
* Waiting

# Package

Packages are the element that has to be delivered to a Drop Point through a Drone.

Package is composed by a name, Drop Point where it has to be delivered, style url and the date when the package has been delivered to Drop Point.

Package has a status that can be:

* Pending
* Sending
* Sent

# Transport

Transports are the representation of the act of deliver a package to Drop Point through a Drone.

Transport is composed by a Package, Drone, Drop Point, the number of steps to complete the Transport calculated by the system when the it begins and the actual step of the Transport updated when Drone sends info about the position.

Transport has a status that can be:

* Active
* Finished

# Style Url

Style url is a model that saves the path to the images used to represent the different Models on Liquid Galaxy and Maps.

Style Url is composed by a name, the url of the maps and the url of the earth of the same element. Every element has two links in case that Liquid Galaxy image and Maps image are different.

# Defined Style

Definde Style is composed by the style url of a droppoint and Logistic Center of the same color. This is used to have a different styles in case that in one city there was more than one Logistic Center.

# Layouts

Layouts is a model that represents layouts in galaxy like logos of project, partner logos...

Layouts is composed by all the information needed to make a KML of Layout and the image path.