At its core, SolarSENSE is a solar powered Raspberry Pi that serves dynamic and static web pages, while also emitting its own wifi hotspot. It communicates with miflora soil sensors via bluetooth, which we then record all the readings and process into basic trends. Here is a guide for the specific programs/libraries/tools that we use to accomplish all these tasks:

# Web
## Flask (http://flask.pocoo.org/)
Flask is a python framework used to develop dynamic web pages. We use flask to build the solarSENSE site that users visit when connecting to the Raspberry Pi
## Nginx ([Documentation](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/))
Nginx is an open source, high performance web server. We use Nginx both to serve the static html files in the digital library portion of the project, and as a reverse proxy to our flask app. Basically, Flask has its own basic web server built in, but nginx give us way more power and flexibility. We set any requests to 11.11.11.11 to go to the flask app, and any requests for 11.11.11.11/digital_library to serve the specific digital library static files. So in order to get Flask and nginx talking to each other, we use uWSGI
uWSGI (https://uwsgi-docs.readthedocs.io/en/latest/)
uWSGI acts like a middle man between nginx and Flask. When someone connects to the Raspberry Pi and requests the project web page, we set up nginx to point to a socket that uWSGI makes. This socket communicates with Flask and gets all the information to and from nginx. So if nginx is the entry, and Flask is the destination, uWSGI is the tunnel to make sure they connect in the most efficient manner.
## MongoDB (https://www.mongodb.com/)
Our database of choice is MongoDB. We use it to store the values from the sensors, and store any saved user information as well, such as the sensors they are using and the number of fields they have.

# Hotspot
The Raspberry Pi 3 Bs wifi chip is capable of receiving and creating a wifi signal at the same time. We created a simple script to enable this mode on the wifi chip every time the Raspberry Pi is started up. The hotspot relies on customizing the services hostapd, dnsmasq, and dhcpcd. You can look inside the .conf files inside of the “setup_stuff” folder inside the project directory for specifics on what they do.

# Soil Sensors
Our team used the miflora soil sensors (looks like this) because of their low cost, and it’s what our project sponsor gave us to use. The work over Bluetooth LE, and we use a MQTT broker to communicate their information to our Mongo database. The MQTT broker we use comes from https://github.com/ThomDietrich/miflora-mqtt-daemon , which me slightly modified to be more towards or liking. We start a process of the miflora-mqtt-daemon once the Raspberry Pi starts up, and it runs forever, polling data at whatever rate we specify. We modified the code to look inside our MongoDB for the mac addresses of the sensors, and modified it to save the results to our specific MongoDB collection.


# Setting Up
In order to streamline the process of setting up all the necessary programs and configuration files, we created a script called setup that you can find in the root directory. You run it by calling sudo bash setup The script will then tell you what flags you are able to pass to it. For instance, if you just wished to setup the database and webserver portions again, you run sudo bash setup databases webserver. Or you can run everything with sudo bash setup all. 
In order to streamline the process even further, we created a custom install image of Raspbian that has the solarSENSE project and all its dependencies setup already. You can find the image here, and the repository to build that image here.
