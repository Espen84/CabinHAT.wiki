# Changelog

## January

## February

For February, the group developed a working protoype using [Node-RED](https://nodered.org/), in junction with [Node-RED dashboard](https://flows.nodered.org/node/node-red-dashboard), and [MySQL](https://www.mysql.com/) database.

![alt text][NodeRedProto]

[NodeRedProto]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/Front.png "Node-RED prototype 1"

For the prototype, the flow in Node-Red looked like this.

![alt text][Node red flow chart]

[Node red flow chart]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/node%20red%20flow.png "Node red flow chart"


## March

For March the group managed to get Node-RED connected to Cloudant database, which is a cloud based, nosql databas service providede by IBM. This was done by installing the [Cloudant](https://www.npmjs.com/package/node-red-node-cf-cloudant) package for Node-RED, and then configuring the flow with the correct credenstials from the IBM Cloudant account. 

![alt text][Cloudant Flow]

[Cloudant Flow]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/cloudant%20flow.PNG "Cloudant Flow"


One of the problems we encountered during development of the prototype was that the credentials for the Cloudant were not accepted. Resulting in a non- functional connection to the IBM Cloudant database. 

![alt text][Failed connection]

[Failed connection]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/failed%20conn.PNG "Failed connection"

After a couple of attempts with different variables it became obvious that the guide for the Cloudnat connection on Node-red was not working as we had intended. In the guides the credentials asked for both the host, and the username. 

![alt text][Node credentials]

[Node credentials]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/username.png "Node-RED Cloudant credentials"

After some troubleshooting, we discovered that the host and the username had to be the same address. Something that the guides did not specify. 

![alt text][Node credentials2]

[Node credentials2]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/node%20red%20credentials.PNG "Node credentials2"

Some testing was done to se if insterting data in the database worked as intended, and so it did. 

![alt text][Cloudant test]

[Cloudant test]: https://github.com/Espen84/CabinHAT/blob/master/pic/nodeRED/CloudantTest.PNG "Cloudant test"

## April