This endpoint returns a list of all known vehicles including their location, battery percentage, and last recorded event.

`https://veoride.geoservices.tamu.edu/api/vehicles/`

**NOTE: Please remember that this endpoint requires an authorization token.**

![VeoRide Bike Locations Snapshot](./images/bikes-snapshot.PNG)

#### Query Properties

This endpoint does not accept any additional parameters.

#### Return Fields

Returned data structure adheres to the [MDS](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/provider/README.md#vehicles).

#### Return Format

The resulting dataset from a data request will be as JSON. This endpoint is not subject to the same data request mechanism that `trips` and `status_changes` are subject to which means this endpoint will return a payload in the above described format.
