This endpoint returns a breakdown of trip points along the route matching the request criteria. The base endpoint is:

`https://nodes.geoservices.tamu.edu/api/veoride/routes/`

**NOTE: Please remember that this endpoint requires an authorization token.**

### Parameters

Query parameters are keys and values appended to the base endpoint that allow the composition of flexible requests that describe the structure, size, and format of the response. As an example, trip query parameters enable making a request that select database rows within a certain time/date range, returning only a few columns, or attributes/properties, (instead of all columns), in one of two formats (csv or json). In this manner, it facilitates making requests for the data of interest which can facilitate analysis.

The structure of a parameter set is, `property_name=value`. The first parameter appended to the base endpoint is prefixed by a `?` character, and any subsequent are delimited with a `&` character.

#### One, Two, and Two+ Query Parameter Examples

*One parameter query*

`https://nodes.geoservices.tamu.edu/api/veoride/routes/?property_name=value`

*Two parameter query*

`https://nodes.geoservices.tamu.edu/api/veoride/routes/?property_name=value&property_name_2=value2`

*Three or more parameter query*

`https://nodes.geoservices.tamu.edu/api/veoride/routes/?property_name=value&property_name_2=value2&property_name3=value3`

#### Query Properties

The following properties can be used in any combination to set response data set constraints:

- id
  - Unique sequential row value for the parent trip
  - Type `number`
- device_id
  - Device IMEI
  - Type `string`
- vehicle_id
  - Vehicle Number
  - type `number`
- trip_id
  - Uniquely generated trip id
  - type `string`
- trip_duration
  - Trip duration in minutes
  - Type `number`
- trip_distance
  - Trip distance in miles
  - Type `number`
- start_time
  - Trip start unix timestamp in milliseconds
  - Type `number`
- end_time
  - Trip end unix timestamp in milliseconds
  - Type `number`

Example:

Restrict rows to those where vehicle_id is equal to `80201930`

`https://nodes.geoservices.tamu.edu/api/veoride/routes/?vehicle_id=80201930&authorization=REPLACE_WITH_AUTH_KEY`

#### Property Operators

All of the allowed query properties can be `_`-suffixed with an sql-like property operator code to further specify data constraints which must be met. The list of allowed operators are:

- gt
  - `>` SQL operator
  - Provide a single value that a property must be greater than
- gte
  - `>=` SQL operator
  - Provide a single value that a property must be greater than or equal
- lt
  - `<` SQL operator
  - Provide a single value that a property must be less than
- lte
  - `<=` SQL Operator
  - Provide a single value that a property must be less than or equal
- eq
  - `=` SQL Operator
  - Provide a single value that a property must be equal to
  - **This is the default operator if no operator is specified**
- not
  - `!=` SQL Operator
  - Provide a single value that a property must not be equal to
- in
  - `IN` SQL Operator
  - Provide a list of comma-delimited values that a property for which a property must meet at *least* once
- notIn
  - `NOT IN` SQL Operator
  - Provide a list of comma-delimited values that a property must not match

The `and` operator is not listed because by default making a request with more than one property implies an intersection.

Examples:

- `start_time_gte=1558032901000`
  - Converts to: `start_time >= 1558032901000`
  - Suffixing `start_time` with `_gte` calls the greater-than-or-equal-to operator on `start_time`
- `vehicle_id=80201930`
  - Converts to: `vehicle_id = 80201930`
  - Since no operator was specified, it defaults to the `eq` operator
- `start_time_gte=1558032901000&vehicle_id = 80201930`
  - Converts to `start_time >= 1558032901000 AND vehicle_id = 80201930`
  - More than two properties implies an intersection and defaults to `AND` operator

#### Return Fields

It may not always make the most sense to retrieve *ALL* table columns so this API requires a reserved `fields` parameter where the value is a list of return columns/attributes/properties.

The available columns for this endpoint are:

- id
  - Database trip id. This value is sequential (starting from 1) and is unique to this service and does not change unless a complete data re-import from VeoRide's servers occurs.
  - Type `number`
- provider_name
  - Bike provider name. 
  - Appears to always be `VeoRide INC.`
  - Type `string`
- provider_id
  - Bike provider id
  - Appears to be the same for any row that has `VeoRide INC.` for provider_name
  - Type `string`
- device_id
  - Unique Device IMEI
  - Type `string`
- vehicle_id
  - Unique Vehicle Number
  - type `number`
- vehicle_type
  - Appears to always be `bicycle`
  - Type `string`
- propulsion_type
  - Appears to always be `human`
  - Type `string`
- trip_id
  - Unique generated trip id. VeoRide does not provide internal trip ID's
  - Type `string`
- trip_duration
  - Trip duration in minutes. Value rounded by VeoRide
  - Type `number`
- trip_distance
  - Trip distance in miles. Value rounded by VeoRide
  - Type `number`
- start_time
  - Trip start time, unix timestamp in milliseconds
  - Type `number`
- end_time
  - Trip end time, unix timestamp in milliseconds
  - Type `number`
- start_date_time
  - Trip start time, GMT
  - Type `string`
- end_date_time
  - Trip end time, GMT
  - Type `string`
- sequence
  - Point sequence index in a given route (numerator)
  - Type `number`
- sequence_max
  - Maximum sequence count of any particular route (denominator)
  - Type `number`
- latitude
  - Latitude of the point along a route
  - Type `number`
- longitude
  - Longitude of the point along a route
  - Type `number`
- accuracy
  - Appears to always be `1`
  - Type `number`
- timestamp
  - Timestamp for a point along a trip route
  - Type `number`

Example:

`https://nodes.geoservices.tamu.edu/api/veoride/routes/?start_time_gt=1557950046000&vehicle_id=80201930&fields=trip_id,sequence_count&authorization=REPLACE_WITH_AUTH_KEY`

Will return the `trip_id` and `sequence_count` for all route points whose parent trip has a start time greater than `1557950046000` **AND** its vehicle_id is equal to `80201930`.

#### Return Format

By default, the API server will send the response as JSON (JavaScript Object Notation). This is a format that browsers natively understand and is great for previewing responses, [with the help of some browser plugins or API Dev/Test Environments](./Additional-Resources#tools), before requesting another format, such as CSV.

To request CSV format instead of JSON, supply the `format` parameter with a value of `csv`. On server response, this will immediately download the results to disk as a text file.

Example: 

`https://nodes.geoservices.tamu.edu/api/veoride/routes/?start_time_gt=1557950046000&vehicle_id=80201930&fields=trip_id,sequence_count&format=csv&authorization=REPLACE_WITH_AUTH_KEY`

#### Data Preview

By default, the API will stream the response as a file which the browser will begin downloading immediately. It can be beneficial to compose a query selecting a data subset and verify the output before downloading a larger data set which can take a long time to download. This can be done by including the `preview` parameter with a `true` value:

`preview=true`

In doing so, the browser will display the data set as plain text (csv or json) and has the added benefit of allowing browsers with [formatting extensions](../Additional-Resources) to work their magic and display text in a more readable format.

**Note** that browsers can only render a limited set of characters and as a result this method will only work for smaller data set responses.