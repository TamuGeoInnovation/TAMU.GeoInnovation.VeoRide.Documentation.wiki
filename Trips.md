This endpoint returns a list of trips and trip columns matching the request criteria. The base endpoint is:

`https://veoride.geoservices.tamu.edu/api/trips/`

**NOTE: Please remember that this endpoint requires an authorization token.**

#### Query Properties

The following properties can be used in any combination to set response dataset constraints:

- `end_time`
  - Required
  - Unix timestamp in milliseconds. This will limit results to include all trips with a trip end time up to and including the provided timestamp.
- `start_time`
  - Optional
  - Unix timestamp in milliseconds. Will limit the time range to include all trips with a starting time equal to or greater than the provided timestamp. Prefer the inclusion of this parameter to limit the lookup and processing time.

Example with no start time:

`https://veoride.geoservices.tamu.edu/api/trips?end_time=1676669527000`

Example with start time:

`https://veoride.geoservices.tamu.edu/api/trips?start_time=1676496727000&end_time=1676669527000`

#### Return Fields

Returned data structure adheres to the [MDS](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/provider/README.md#trips).

#### Return Format

The resulting dataset from a data request will be as JSON.
