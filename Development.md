# Development

### This page contains the entire development process in more details.

<hr>

## January
The group used this month to decide what project to develop, and to plan how the project would be executed. As product owners, we had to find out what we wanted to system to contain and define requirements from this.
We created User Stories from the requirements, which we again prioritized according to the [MoSCoW method](https://en.wikipedia.org/wiki/MoSCoW_method).

#### Product owner requirements
Picture of weather conditions (Undecided interval)
Showing temperature
Showing humidity
History of weather data
Possibility of connecting several sensors 
The solution should be web-based 
Easy to use and set-up

#### User Stories
1. In order to know whether I need to adjust the heating, as a cabin owner I want a solution that helps me make a decision. 

2. As a cabin owner, I would like to see the humidity inside the cabin, so that I can perform maintenance when it is needed, and adjust ventilation.

3. As a cabin owner, I want a web based solution where I can view data about my cabin, evaluate if maintenance is needed, as long as I have network connection.

4. As a cabin owner, I want to see a picture of the weather-conditions outside my cabin to see if I need to go there to check up on things, or shovel snow.

5. As a cabin owner, I want to be able to add several sensor units, in order to have overview of more rooms.

6. As a cabin owner, I would like to see the weather data for the previous week, in order to get an impression of the general status of my cabin for this period.

#### Prioritization
Must have:

1-4

Should have:

6

Could have:

5

#### Technologies
The group used this month to find out which technologies we wanted to include in the system. After some research and consulting, we found that [Node-RED](https://nodered.org/) looked promising and we belived it could be a good fit for our project. We thought this because it was well documented, and the operations of extracting, storing and displaying data seemed pretty straight forward by connecting different nodes in the flows. For storing the data the group looked into different cloud solutions such as [Digital Ocean](https://www.digitalocean.com/products/managed-databases/) and [IBM Cloud](https://www.ibm.com/cloud/). We found that [MySQL](https://www.mysql.com/) would be the best fit, as it was an open source relational database that we were all familiar with.

<hr> 

## February

The group developed a working protoype using [Node-RED](https://nodered.org/), in junction with [Node-RED dashboard](https://flows.nodered.org/node/node-red-dashboard), and [MySQL](https://www.mysql.com/) database.

This is what the Node-RED Dashboard looked like. 

![alt text][NodeRedProto]

[NodeRedProto]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/Front.png "Node-RED prototype 1"

For the prototype, the flow in Node-RED looked like this.

![alt text][Node red flow chart]

[Node red flow chart]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/node%20red%20flow.png "Node red flow chart"

Here is a simple explanation of how the different nodes in the flow cooperate. 

<h4>Gauges</h4>
The Sense HAT node gathers data from the [Raspberry Pi's Sense Hat](https://www.raspberrypi.org/products/sense-hat/) and sends several variables.
The gauges pick up on certain variables to display temperature, humidity and air pressure.

<h4>Command repeater</h4>
These two nodes do the following:<br>

The repeater sends a signal every 10 seconds (does not matter what signal).
The signal triggers the command node.

The command node gets a signal and executes the command. The command in this node is for using the 
[Raspberry Pi's connected webcamera](https://www.raspberrypi.org/products/camera-module-v2/) to take a screenshot and save it as picture.jpg under home/pi/httpstatic.
<h4>Picture URL refresher</h4>
The picture URL refresher has two nodes:

The timestamp node sends a timestamp to the template node every 10 seconds.

The template node is displaying an image with a source of /picture.jpg?{{msg.payload}}. This refers to the picture.jpg stored under /home/pi/httpstatic, and the {{msg.payload}} takes the timestamp from the timestamp node and puts it in the source URL AFTER the questionmark.

Without the URL refresh, the browser would simply cache the image, and even when asked to refresh, it would see that the source of the image is the same, and thus not refresh the image. (unless the entire page is loaded again by manual refreshing).

<hr>

## March

The group managed to get Node-RED connected to Cloudant database, which is a cloud based, NoSQL database service provided by IBM. This was done by installing the [Cloudant](https://www.npmjs.com/package/node-red-node-cf-cloudant) package for Node-RED, and then configuring the flow with the correct credenstials from the IBM Cloudant account. 

![alt text][Cloudant Flow]

[Cloudant Flow]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/cloudant%20flow.PNG "Cloudant Flow"


One of the problems we encountered during development of the prototype was that the credentials for Cloudant were not accepted. This resulted in a non-functional connection to the IBM Cloudant database. 

![alt text][Failed connection]

[Failed connection]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/failed%20conn.PNG "Failed connection"

After a couple of attempts with different variables it became obvious that the guide for the Cloudnat connection on Node-RED was not working as intended. In the guides the credentials asked for both the host, and the username. 

![alt text][Node credentials]

[Node credentials]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/username.png "Node-RED Cloudant credentials"

After some troubleshooting, we discovered that the host and the username had to be the same address. Something that the guides did not specify. 

![alt text][Node credentials2]

[Node credentials2]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/node%20red%20credentials.PNG "Node credentials2"

Some testing was done to se if insterting data in the database worked as intended, which it did. 

![alt text][Cloudant test]

[Cloudant test]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/CloudantTest.PNG "Cloudant test"

<hr>

## April

By now the group had now come to the realization that we felt locked in terms of what we could do with the Node-RED Dashboard.
We found that it was difficult or impossible to customize the dashboard layout. The group therefore decided to discard the Node-RED implementation, and rather develop an application with a web-dashboard ourselves. This would gives us more freedom to tailor the system for our requirements, to choose how the dashboard would look, and how the system would function and operate.

The group also started to plan a way that the project could easily be downloaded, set up, and deployed. We decided to look in to [Docker](https://www.docker.com/why-docker) as this seemed like a great tool for the task. With Docker we would be able to create an image of the system, which could be run as a container. This would spare the end user all the hastle of setting up the project. With that said, Python comes with a package installer called [pip](https://pip.pypa.io/en/stable/) which also makes it much easier to set up the project. After having looked in to both technologies, the group settled with the pip package installer. The reason for this was that pip comes installed with Python, and Raspberry Pi comes with Python installed, so there is no need to install any new. There is not really a use for a docker image in this setting. If you need to isolate the app, using Python's virtual environment would probably be more fitting.

#### Technologies
We moved away from Node-RED to [Flask](http://flask.pocoo.org)
 , which is a [Python-based](https://www.python.org/) web framework. We also decided to use [SQLite](https://www.sqlite.org/index.html) 
as our database solution. SQLite is a lightweight relational database, which was easy to implement with Flask. For the frontend we decided to go with Bootstrap because it gives us a professional look while being easy to implement.

Another reason for choosing a web framework within Python was because the APIs to both the camera and Sense HAT were written in Python. This made it easy to query the APIs within the Flask app. Naturally, the subprogram which records the sensor data is also written in Python. Read more about the architecture [here](https://github.com/Espen84/CabinHAT/blob/master/SYSARCH-CODE-REQUIREMENTS.md).

In the dashboard, you can refresh the sensor data at your request. When you click the 'refresh data'-button, getJson() is called.

![alt text](https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/code_example_getjson.png "jQuery call getJson()")

The request to ```/json``` results in this route function to be called in the Flask app. This reads the sensor data and returns it in JSON format.

![alt text](https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/code_example_json.png "Flask call json")
<hr>

## May

The system is now more or less finished, so now the group has turned to documenting the project, and setting up the Github page properly. This includes writing the Wiki pages, setting up the installation guide, etc. This is what the final web dashboard looks like: 

![alt text][Web Dashboard]

[Web Dashboard]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/Skjermbilde%202019-05-05%20kl.%2013.33.25.png "Web Dashboard"

We have also implemented dummy APIs to the camera and sensor module in order for non-rasbian OS to be able to run the dashboard. This is done at import. If the import of the proper APIs fail, the program imports the dummy APIs. These APIs returns bogus data, just to imitate the program.

![alt text]( https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/code_example_import.png "Importing APIs")

<hr>