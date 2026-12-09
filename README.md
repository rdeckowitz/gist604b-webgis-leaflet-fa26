# GIST 604B – WebGIS & Full-Stack Orchestration
Repository for building an interactive web mapping application using HTML, CSS, JavaScript, and Leaflet.

**Student:** Rianna Deckowitz
**Course:** GIST 604B – Open Source GIS
**Module:** M6: WebGIS & Full-Stack Orchestration
**University of Arizona**

## Project Description
In this project, I completed development in a local environment and built a Leaflet web map using HTML and Javascript to show Chicago city neighborhood and the train lines and stations that service them. 

## Tools and Technologies
- VS Code
- ArcGIS Pro (for exporting data in GeoJSON format)
- Leaflet

## What I Did
- Export shapefile data from ArcGIS Pro in .geojson format, including a point file, a line file, and a polygon file
- add GeoJSON datasets to repository in VS Code
- install npm and start local host server for the web map
- add basemap, zoom controls, a scale bar, all datasets, and a pop-up to the webmap

## How to View / Run
Link to webmap: https://rdeckowitz.github.io/gist604b-webgis-leaflet-fa26/

## Repository Structure
    .
    ├── data/
    │   ├── your_point_layer.geojson
    │   ├── your_line_layer.geojson
    │   └── your_polygon_layer.geojson
    ├── js/
    │   └── your_js_file.js
    ├── css/
    │   └── your_css_file.css
    ├── index.html
    ├── package.json
    ├── package-lock.json
    ├── .gitignore
    └── README.md
