1. [City](#city)
2. [Logistic Center](#logistic-center)
3. [Drop Point](#drop-point)
4. [Drone](#drone)
5. [Transport](#transport)
6. [Defined Style](#defined-style)
7. [Style Url](#style-url)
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

