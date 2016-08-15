![Drone Logistics Platform](https://github.com/xavics/DLP/blob/master/dlp/static/images/logos/dlp.png)

1. [What is DLP?](#what-is-dlp)
2. [What is Liquid Galaxy?](#what-is-liquid-galaxy)
3. [How it works?](#how-it-works)

# What is DLP?

The main aim of the **DLP**(**Drone Logistics Platform**) Project is to be a platform which acts as a logistic distribution platform and the visualization of the information relative with this project in the Liquid Galaxy platform.

# What is Liquid Galaxy?

Liquid Galaxy provides an immersive Google Earth experience like never before. Step inside a chamber of monitors arranged in a circle around you, and fly anywhere in the world in seconds. Mountains, buildings, valleys, and even the ocean floor fill your peripheral vision. 

[More information.](https://www.google.com/earth/explore/showcase/liquidgalaxy.html)

# How it works?

This project uses celery as a task manager to check if a new package arrived to any Logistic center(wharehouse) of the system. Then checks if there is a Drone available to deliver this package and if the weather is good enough to fly with security, the drone will begin the deliver of the package.

This drone will send every second its position to DLP which will use this information to show the position to the Liquid Galaxy Platform. 