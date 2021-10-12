The purpose of this application is data dissemination as well as flexible and convenient dataset downloads of data consumed directly from VeoRide's API service.

This application has no GUI (graphical user interface) and the only way to retrieve data is by composing `GET` requests with parameters that describe the data response. Request composition can be done directly through any browser but [there are desktop tools that can make URL composition easier, such as Postman](./Additional-Resources#tools).

This application is hosted live @ [https://veoride.geoservices.tamu.edu/api/](https://veoride.geoservices.tamu.edu/api/).

### API Resources

The application currently only supports three (3) resources as separate endpoints. All resource output formats follow the [Mobility Data Specification](https://github.com/openmobilityfoundation/mobility-data-specification/) unless specified otherwise by optional query parameters.

- `trips`
  - Returns historical trip data including the route (path).
- `status_changes`
  - Returns historical vehicle event status changes. A full list of qualifying events can be found [here](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/general-information.md#vehicle-state-events).
  - This resource can be used to infer the location of a bike through time.
- `vehicles`
  - Location of last reported location for all registered vehicles along with their status

Each endpoint accepts specific query parameters that describe the responses' format and structure.

For endpoint-specific query parameters, please see the respective sections located in the sidebar.

### Data Requests

In order to ensure service availability and uptime, this application does not stream data results to the client immediately for `trips` and `status_changes`. Instead, each submitted request is queued and processed in the background the server. Retrieving your dataset is a multi-step process.

Upon submitting a data request for either `trips` or `status_changes` the response will include a job id and url that can be used for monitoring the status for the data request. An example of a data request response:

```js
{
    "resource": "trips",
    "parameters": {
        "end_time": "1632977156000"
    },
    "id": "94d8cb09-766f-451e-82e9-68df532730aa",
    "status": "queued",
    "statusUrl": "https://veoride.geoservices.tamu.edu/api/trips/94d8cb09-766f-451e-82e9-68df532730aa"
}
```

The `id` property represents the unique identifier for the data request.

The `status` property represents the processing state for the data request. It can be one of:

- `queued`: Is in line to be processed. Requests are processed in a first in, first out manner.
- `processing`: Data request is being processed. Depending on the parameters, this process can take seconds to tens of minutes
- `failed`: An error ocurred compiling the dataset with the provided parameters. Confirm you request parameters and if the issue persist contact the project maintainer.
- `complete`: The data request has been processed and is ready to download

The `statusUrl` is a link that can be called to check on the latest status of the data request. This is the only way to get an update on the status of the data request. Sending requests to the same resource endpoint (`trips` or `status_changes`) instead of the status url will result in submitting additional data requests.

Visiting the `statusUrl` will return a similar output but will instead return a `downloadUrl` property instead of a `statusUrl`.

```js
{
   "id": "94d8cb09-766f-451e-82e9-68df532730aa",
   "status": "processing",
   "resource": "trips",
   "parameters": {
       "end_time": "1632977156000"
   },
   "downloadUrl": null
}
```

The `downloadUrl` will remain `null` unless the data request reaches the `completed` status. Once it's reached, you can visit the resulting download url to download your prepared dataset.

Download links are valid for a maximum of 15 days.
