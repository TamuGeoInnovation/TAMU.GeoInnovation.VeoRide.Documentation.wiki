### Authorization

All endpoints are protected to prevent unauthorized parties from making data requests. This means any endpoint must include an `authorization` token as an additional query parameter **OR** must be included in the request header.

An example URL with the authorization parameter and token:

`https://nodes.geoservices.tamu.edu/api/veoride/trips/?start_time_gt=1557950046000&fields=trip_id&authorization=REPLACE_THIS_TEXT_WITH_YOUR_TOKEN`

**NOTE:** Your issued token must not be publicly exposed or shared with unauthorized parties.