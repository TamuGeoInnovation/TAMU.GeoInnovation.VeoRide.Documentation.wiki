This application consumes and stores data directly from VeoRide's API servers and allows flexible data requests and download for interested parties.

This application has no GUI (graphical user interface) and as such the only way to retrieve data is by composing URL's with parameters that describe the data response. Data can be directly requested through any browser but [there are desktop tools that can make URL composition easier, such as Postman](./Additional-Resources#tools).

### Data Requests

This application is hosted live @ [https://nodes.geoservices.tamu.edu/api/veoride/](https://nodes.geoservices.tamu.edu/api/veoride/). This URL is also the URL base. Data category requests are made by appending application endpoint names and parameters to the URL.

### Endpoints

The application currently only supports three (3) endpoints:

- Trips
  - Returns top-level information for trips such as `trip_id`, `bike_id` `start_date_time`, `start_latitude`, etc.
- Routes
  - Returns geometry sequence data for trips such as `sequence`, `latitude`, `longitude`, etc.
- Bikes
  - Returns latest bike locations.

Each endpoint accepts specific query parameters that describe the responses' format and structure.

For endpoint-specific query parameters, please see the respective sections located in the sidebar.