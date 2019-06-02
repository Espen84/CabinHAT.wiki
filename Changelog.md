# Changelog 

### The changelog will contain a summary of the changes, month by month

<hr>

## January

### Added
<ul>
<li>Decided on what to develop</li>
<li>Established systems requirements</li>
<li>Developed user stories</li>
<li>Prioritized the user stories according to the MoSCoW-model</li>
<li>Developed a white paper, describing our envisioned product</li>
</ul>


<hr>

## February

### Added
<ul>
<li>Looking into different open source technologies that can be used to develop our product</li>
<li>The group decides to use Node-Red with a MySQL database</li>
<li>A working Node-Red flow, which can represent a prototype of our product</li>
<li>A Node-Red Dashboard with gauges, displaying weather data</li>
</ul>

<hr>

## March

### Added
<ul>
<li>Cloudant node in the Node-Red flow</li>
<li></li>
</ul>

### Changed
<ul>
<li>Tweeked the Node-Red flows, to be connected to IBM Cloudant</li>

</ul>

<hr>

## April

### Added
<ul>
<li></li>
</ul>

### Changed

<ul>
<li>Moved from Node-Red to the Flask framework</li>
<li>Moved from MySQL/Cloudant over to SQLite</li>
</ul>

The group have now moved over to the [Flask](http://flask.pocoo.org/) web framework, together with an [SQLite](https://www.sqlite.org/about.html) database. CabinHAT now consists of three (four with frontend) main components: Flask backend, SQLite DB and a vanilla Python program for recording the sensor data to the database. Read more [here](https://github.com/Espen84/CabinHAT/blob/master/SYSARCH-CODE-REQUIREMENTS.md).
This month primarily went into developing the web application.

<hr>

## May

### Added

<ul>
<li>Finishing touches to the application</li>
<li>Properly documentation of the project</li>
</ul>