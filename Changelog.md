# Changelog 

### The changelog will contain changes month by month.

<hr>

## January


#### Product owner requirements
Picture of weather conditions (Undecided interval)
Showing temperature
Showing humidity
History of weather data
Possibility of connecting several sensors 
The solution should be web-based 
Easy to use and set-up

#### User Stories
1 In order to know whether I need to adjust the heating, as a cabin owner I want a solution that helps me make a decision. 

2 As a cabin owner, I would like to see the humidity inside the cabin, so that I can perform maintenance when it is needed, and adjust ventilation.

3 As a cabin owner, I want a web based solution where I can view data about my cabin, evaluate if maintenance is needed, as long as I have network connection.

4 As a cabin owner, I want to see a picture of the weather-conditions outside my cabin to see if I need to go there to check up on things, or shovel snow.

5 As a cabin owner, I want to be able to add several sensor units, in order to have overview of more rooms.

6 As a cabin owner, I would like to see the weather data for the previous week, in order to get an impression of the general status of my cabin for this period.

#### Prioritization
Must have:

1-4

Should have:

6

Could have:

5
<hr>

## February


The group developed a working protoype using [Node-RED](https://nodered.org/), in junction with [Node-RED dashboard](https://flows.nodered.org/node/node-red-dashboard), and [MySQL](https://www.mysql.com/) database.

This is what the Node-RED Dashboard looked like. 

![alt text][NodeRedProto]

[NodeRedProto]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/Front.png "Node-RED prototype 1"

For the prototype, the flow in Node-RED looked like this.

![alt text][Node red flow chart]

[Node red flow chart]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/node%20red%20flow.png "Node red flow chart"

<hr>

## March

Connecting to Cloudant.

![alt text][Cloudant Flow]

[Cloudant Flow]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/cloudant%20flow.PNG "Cloudant Flow"





After some troubleshooting, we discovered that the host and the username had to be the same address. Something that the guides did not specify. 

![alt text][Node credentials2]

[Node credentials2]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/node%20red%20credentials.PNG "Node credentials2"

Some testing was done to se if insterting data in the database worked as intended, which it did. 

![alt text][Cloudant test]

[Cloudant test]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/CloudantTest.PNG "Cloudant test"

<hr>

## April

By now the group had now come to the realization that we felt locked in terms of what we could do with the Node-RED Dashboard.
We found that it was difficult or impossible to customize the dashboard layout. The group therefore decided to discard the Node-RED implementation, and wrather develop an application with a web-dashboard ourselves. This would gives us more freedom to tailor the system for our requirements, to choose how the dashboard would look, and how the system would function and operate. 

#### Technologies<br>
We moved away from Node-RED to [Flask](http://flask.pocoo.org)
 , which is a [Python-based](https://www.python.org/) web framework. We also decided to use [SQLite](https://www.sqlite.org/index.html) 
as our database solution. SQLite is a lightweight relational database, which was easy to implement with Flask.