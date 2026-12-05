# Metro-Systems-of-the-World

## About the Map
This map displays the metro systems of the world, with three data layer toggles: system length, stations, and ridership. The map was created as part of a web mapping class lab project and is designed to provide an interactive overview of metro systems by different size metrics, along with where that system ranks in the selected stat when compared to other systems - displayed in each tooltip when hovering over the circle. The map also displays the subway lines for the largest metro systems when zoomed into them, providing additional functionality. Try zooming in!

## Map Features
The web map includes:

- The metro systems of the world, with graduated circles showing the system size in from smallest to largest in the stat that is toggled on

- An interactive Leaflet basemap

- A layer on the basemap showing the metro lines for the largest systems when zoomed in

- A tooltip that pops up upon hovering over a circle, showing important toggled stats

## Methods
The web map was created using HTML, CSS, and JavaScript, with the Leaflet JavaScript library used to create the interactive map. The metro system data was gathered from a Wikipedia Article that compares the system stats. The coordinates for each system center point were gathered from Google Maps. The metro stats data and coordinates were then opened, edited, and exported as a GeoJSON file. That GeoJSON file was then used in the web map as the circle points and resort stats.

Leaflet was used to display the circles and provide the interactive mapping functionality, while HTML and CSS were used to structure and style the web page.

## Data Sources
The Ski Resort Data was gathered via Wikipedia: [List of metro systems](https://en.wikipedia.org/wiki/List_of_metro_systems)

The basemap was found through [Leaflet Provider Demo](https://leaflet-extras.github.io/leaflet-providers/preview/) and is from [ESRI](https://www.esri.com/en-us/home).
The metro lines layer was gathered through [Open Street Map](https://www.openstreetmap.org/#map=4/38.03/-117.77)
