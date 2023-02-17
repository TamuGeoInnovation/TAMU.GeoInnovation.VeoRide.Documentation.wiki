This endpoint returns a list of status changes and status change columns matching the request criteria. The base endpoint is:

`https://veoride.geoservices.tamu.edu/api/status-changes/`

**NOTE: Please remember that this endpoint requires an authorization token.**

#### Query Properties

The following properties can be used in any combination to set response dataset constraints:

- `event_time`
  - Required
  - Unix timestamp in milliseconds. This will limit results to include all status changes with a event time up to and including the provided timestamp.
- `event_time_start`
  - Optional
  - Unix timestamp in milliseconds. Will limit the time range to include all status changes with an event time starting with and including the provided timestamp. Prefer the inclusion of this parameter to limit the lookup and processing time.

Example with no start time:

`https://veoride.geoservices.tamu.edu/api/status-changes?event_time=1676669527000`

Example with start time:

`https://veoride.geoservices.tamu.edu/api/status-changes?event_time_start=1676496727000&event_time=1676669527000`

#### Return Fields

Returned data structure adheres to the [MDS](https://github.com/openmobilityfoundation/mobility-data-specification/blob/main/provider/README.md#status-changes).

#### Return Format

The resulting dataset from a data request will be as JSON.
