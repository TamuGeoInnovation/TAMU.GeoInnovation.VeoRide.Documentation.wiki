This endpoint returns a list of unique bikes and their associated requested fields. The base endpoint is:

`https://nodes.geoservices.tamu.edu/api/veoride/bikes/`

**NOTE: Please remember that this endpoint requires an authorization token.**

![VeoRide Bike Locations Snapshot](./images/bikes-snapshot.PNG)

#### Return Fields

Since it may not always make the most sense to retrieve _ALL_ table columns, this API **requires** a reserved `fields` parameter where the value is a list of return columns/attributes/properties.

The available columns for this endpoint are:

- id
  - Database bike id. This unique and sequential (starting from `1`) value representing the bike entry row id.
  - Type `number`
- bikeId
  - Provider bike identification number. A new row is added when a new bike (never before seen) has been added or when the location (`lat` **OR** `lon`) of a given bike changes by any amount. Consequently, values this column are not unique.
  - Type `number`
- lat
  - Recorded latitude value for a given bike row.
  - Type `string`
- lon
  - Recorded longitude value for a given bike row.
  - Type `string`
- isReserved
  - Represents whether bike at `lastSeenAtPos` time is in use?
  - type `number`
  - Value is `1` for `true`
  - Value is `0` for `false`
- isDisabled
  - Represents whether bike at `lastSeenAtPos` time has been marked as non-operational?
  - Type `number`
  - Value is `1` for `true`
  - Value is `0` for `false`
- createdAt
  - Describes the date timestamp the bike row was added to the database. This happens when an entirely new bike is added, or when a previously tracked bike reports an updated location.
  - Type `string`
- lastSeenAtPos
  - Unix timestamp, in milliseconds describing the last time a given bike was seen at the same location (`lat` **AND** `lon`). Linger time (in milliseconds) for a bike at a given location can be expressed as `createdAt` (minus) `lastSeenAtPos`.
  - Type `number`
- linger_time_minutes
  - Alias for `lastSeenAtPos` with a transformation factor describing linger time in minutes.
  - Type `number`
- linger_time_hours
  - Alias for `lastSeenAtPos` with a transformation factor describing linger time in hours.
  - Type `number`
- linger_time_days
  - Alias for `lastSeenAtPos` with a transformation factor describing linger time in days.
  - Type `number`

Example:

`http://nodes.geoservices.tamu.edu/api/veoride/bikes/?fields=id,lat,lon,linger_time_minutes&authorization=REPLACE_WITH_AUTH_KEY`

Will return a collection of latest unique bikes with the row id, bike latitude and longitude, and linger time in minutes.

#### Return Format

This API **requires** a format query parameter which determines the response output format. The supported output formats include:

- json ([Output Example](./examples/data/bikes-json.json))
- geojson ([Output Example](./examples/data/bikes-geojson.json))
- csv ([Output Example](./examples/data/bikes-csv.csv))

Example:

`http://nodes.geoservices.tamu.edu/api/veoride/bikes/?format=json&fields=lat,lon,linger_time_minutes&authorization=REPLACE_WITH_AUTH_KEY`

The above will request latest unique bikes in JSON (JavaScript Object Notation) format. Replace `json` with the desired output format.

#### Data Preview

By default, the API will stream the response as a file which the browser will begin downloading immediately. It can be beneficial to compose a query selecting a data subset and verify the output before downloading a larger data set which can take a long time to download. This can be done by including the `preview` parameter with a `true` value:

`preview=true`

In doing so, the browser will display the data set as plain text (csv, json, or geojson) and has the added benefit of allowing browsers with [formatting extensions](../Additional-Resources) to work their magic and display text in a more readable format.

**Note** that browsers can only render a limited set of characters and as a result this method will only work for smaller data set responses.
