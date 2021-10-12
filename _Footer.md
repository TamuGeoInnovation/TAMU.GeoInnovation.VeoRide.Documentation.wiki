### Authorization

All endpoints are protected to prevent unauthorized parties from making data requests. This means any request to the API must include your access token in the request headers using the Bearer authentication scheme **_OR_** include the `access_token` as an additional query parameter.

An example URL with the `access_token` parameter and token:

`https://veoride.geoservices.tamu.edu/api/vehicles?access_token=your_token_here`

An example using the Bearer authentication scheme using cURL:

`curl --location --request GET 'https://veoride.geoservices.tamu.edu/api/vehicles?access_token=your_token_here`

**NOTE:** Your issued token must not be intentionally or accidentally exposed to the public or shared with unauthorized parties.
