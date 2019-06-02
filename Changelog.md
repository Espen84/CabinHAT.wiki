# Changelog 

### The changelog will contain a summary of the changes, month by month

<hr>

## January

#### The group decided to develop an indoor weatherstation, made to monitor the indoor climate of cabins.

<ul>
<li>Decided on what to develop</li>
<li>Established our systems requirements</li>
<li>Developed user stories</li>
<li>Prioritized the user stories according to the MoSCoW-model</li>
<li>Developed a white paper, describing our envisioned product</li>
</ul>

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
<hr>

## February

<ul>
<li>Looking into different open source technologies that can be used to develop our product</li>
<li>The group decides to use Node-Red with a MySQL database</li>
<li>Working on developing a Node-Red flow, which can represent a prototype of our product</li>
<li></li>
</ul>
The group developed a working protoype using [Node-RED](https://nodered.org/), in junction with [Node-RED dashboard](https://flows.nodered.org/node/node-red-dashboard), and [MySQL](https://www.mysql.com/) database.

This is what the Node-RED Dashboard looked like. 

![alt text][NodeRedProto]

[NodeRedProto]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/Front.png "Node-RED prototype 1"

For the prototype, the flow in Node-RED looked like this.

![alt text][Node red flow chart]

[Node red flow chart]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/node%20red%20flow.png "Node red flow chart"

<hr>

## March


<ul>
<li>Trying to connect IBM Cloudant to the Node-Red flows, as an alternative to MySQL</li>
<li></li>
</ul>
Connecting to Cloudant.

![alt text][Cloudant Flow]

[Cloudant Flow]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/cloudant%20flow.PNG "Cloudant Flow"

Some testing was done to se if insterting data in the database worked as intended, which it did. 

![alt text][Cloudant test]

[Cloudant test]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/CloudantTest.PNG "Cloudant test"

<hr>

## April

The group have now moved over to the [Flask](http://flask.pocoo.org/) web framework, together with an [SQLite](https://www.sqlite.org/about.html) database. CabinHAT now consists of three (four with frontend) main components: Flask backend, SQLite DB and a vanilla Python program for recording the sensor data to the database. Read more [here](https://github.com/Espen84/CabinHAT/blob/master/SYSARCH-CODE-REQUIREMENTS.md).
This month primarily went into developing the web application.

<hr>

## May

The web application is now finished. We are now working on documenting the project.


This is what the dashboard looks like:
![alt text][Flask Dashboard]

[Flask Dashboard]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/Skjermbilde%202019-05-05%20kl.%2013.33.25.png "Flask Dashboard"
