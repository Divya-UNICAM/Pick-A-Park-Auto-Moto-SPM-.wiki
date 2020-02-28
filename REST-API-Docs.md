RESTful API for the Unicam SPM project "Pick-a-Park"

### POST /api/users/register

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/users/register |
| Description | Sign-up service for users |
| Resource URI | /api/users/register |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | application/text |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th></tr><tr><td>name</td><td>string</td><td>The name of the user</td></tr><tr><td>email</td><td>string w/ email format</td><td>The email of the user</td></tr><tr><td>password</td><td>string w/ constraints</td><td>The password of the user</td></tr><tr><td>privileges</td><td>number</td><td>The level of permission</td></tr><tr><td>domain</td><td>string</td><td>The domain (postcode) of the municipality where the user is operating</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr></tr><tr><td>200 OK</td><td>string</td><td>Text message warning the user he/she can log in</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/users/login

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/users/login |
| Description | Log in service for users |
| Resource URI | /api/users/login |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | application/text w/ cookie |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr><tr><td>email</td><td>string w/ email format</td><td>The email of the user</td></tr><tr><td>password</td><td>string w/ constraints</td><td>The password of the user</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr></tr><tr><td>200 OK</td><td>string</td><td>Returns the url to the dashboard page to be redirected, plus a cookie to identify the user</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr></tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |


### DELETE /api/users/delete

| Parameters | Description |
| ---- | ---------- |
| Name | DELETE /api/users/delete |
| Description | Deletion service for users |
| Resource URI | /api/users/delete |
| Method | DELETE |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>'Cookie'</td><td>string</td><td>Token identifier of user</td></tr></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th></tr><tr><td>200 OK</td><td>JSON</td><td>The deleted user</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/request

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/request |
| Description | Service for letting drivers sending parking requests |
| Resource URI | /api/request |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th></tr><tr><td>startingLocation</td><td>object</td><td>coordinates of the driver's starting location</td></tr><tr><td>targetLocation</td><td>object</td><td>coordinates of the driver's target location</td></tr><tr><td>date</td><td>Date/string</td><td>The date when the driver will reach/park in its target location</td></tr><tr><td>duration</td><td>number</td><td>How much time the driver's car will be parked</td></tr><tr><td>licensePlate</td><td>string</td><td>The driver's license plate ID for security recognition</td></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON w/ cookie</td><td>Cookie to identify the request for payment plus the request in JSON format</td></tr><tr></tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/pay

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/pay |
| Description | Service for letting drivers pay for the booked parking place |
| Resource URI | /api/pay |
| Method | POST |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>'Cookie'</td><td>string</td><td>Token identifying the user</td></tr></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th></tr><tr><td>200 OK</td><td>JSON</td><td>JSON object containing the orderID to pass to the payment middleware</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message warning the user if a non valid transaction happens</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/pay/success

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/pay/success |
| Description | Middleware service for routing driver to route map after payment is successful |
| Resource URI | /api/pay/success |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/text |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>302 Found</td><td>string w/ cookie</td><td>Redirect the driver to map route</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></tr></table> |

### GET /api/pay/cancel

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/pay/cancel |
| Description | Middleware service for enabling user to cancel payment |
| Resource URI | /api/pay/cancel |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/text |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>200 OK</td><td>string</td><td>Text message confirming the payment is cancelled</td></tr></tr></table> |

### <del>GET /api/directions</del>
#### The functionality of this service has been integrated inside [POST /api/pay](#post-apipay)

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/directions |
| Description | Retrieve the route path to destination |
| Resource URI | /api/directions |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/text |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>The identifier of the request</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>string</td><td>The url to be redirected to with the route path</td></tr></table> |


### <del>GET /api/place/autocomplete/{output}</del>
#### This service has been replaced by Google Maps Autocomplete

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/place/autocomplete/{output} |
| Description | Autocomplete a partial input location string |
| Resource URI | /api/place/autocomplete/{output} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/text |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>output</td><td>string</td><td>The format of the result</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>term</td><td>string</td><td>The partial input location</td></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>List containing the possible autocomplete for term</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in query</td></tr></table> |

### <del>GET /api/place/distance</del>
#### This service has been converted into a function and used in the request

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/place/distance |
| Description | Calculate the distance between two locations |
| Resource URI | /api/place/distance |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/text |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>stLat</td><td>number</td><td>The latitute of the starting location</td></tr><tr><td>stLng</td><td>number</td><td>The longitude of the starting location</td></tr><tr><td>tgLat</td><td>number</td><td>The latitude of the target location</td></tr><tr><td>tgLng</td><td>number</td><td>The longitude of the target location</td></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>number</td><td>The distance between the two locations</td></tr></table> |

### POST /api/place/tracking

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/place/tracking |
| Description | Service for tracking the position of driver's to destination |
| Resource URI | /api/place/tracking |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | application/text |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token identifying the request</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>lat</td><td>number</td><td>Current driver's latitude</td></tr><tr><td>lng</td><td>number</td><td>Current driver's longitude</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>302 Found</td><td>string w/ cookie</td><td>Redirect the user to the new map route if parking changes</td></tr><tr><td>304 Not Modified</td><td></td><td>Do nothing if parking doesn't change</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the request when cookie is missing</td></tr></table> |


### POST /api/dashboard/municipalities

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/municipalities |
| Description | Service for adding a new municipality in the system |
| Resource URI | /api/dashboard/municipalities |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>User authorization token</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>name</td><td>string</td><td>The name of the municipality to be added</td></tr><tr><td>province</td><td>string</td><td>The province under which the municipality is located</td></tr><tr><td>region</td><td>string</td><td>The region in which the municipality is located</td></tr><tr><td>postcode</td><td>string</td><td>The postcode of the municipality to be added</td></tr><tr><td>location</td><td>object</td><td>Object containing latitude and longitude pair of the location</td></tr><tr><td>pricePerMinute</td><td>number</td><td>The price per KM (typo in the name of the parameter) that the municipality assigned to their Parkings</td></tr><tr><td>date</td><td>Date/string</td><td>The date at which the municipality has been added to the system</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>Returns added municipality</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/municipalities

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/municipalities |
| Description | Service for retrieving municipalities |
| Resource URI | /api/dashboard/municipalities |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>List of the retrieved municipalities</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality when cookie is missing</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### PUT /api/dashboard/municipalities

| Parameters | Description |
| ---- | ---------- |
| Name | PUT /api/dashboard/municipalities |
| Description | Service for updating the price of a municipality |
| Resource URI | /api/dashboard/municipalities |
| Method | PUT |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>pricePerMinute</td><td>number</td><td>The new price to replace the old one</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The updated municipality</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality when cookie is missing</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/municipalities/tasks

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/municipalities/tasks |
| Description | Retrieve all tasks that are open and need to be resolved |
| Resource URI | /api/dashboard/municipalities/tasks |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/json |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td><td>JSON</td><td>The list of open tasks</td></tr></tr></table> |

### GET /api/dashboard/parkingplaces

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/parkingplaces |
| Description | Retrieve all parking places from all municipalities |
| Resource URI | /api/dashboard/parkingplaces |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>detailed</td><td>boolean</td><td>Specify if the municipality id must be replaced with its name</td></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>List of parking places</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality when cookie is missing</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/parkingplaces

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/parkingplaces |
| Description | Add a new parking place to a municipality |
| Resource URI | /api/dashboard/parkingplaces |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th></tr><tr><td>municipality</td><td>string</td><td>ID of the municipality in which the parking place will be located<td></tr><tr><td>location</td><td>object</td><td>JSON object with latitude, longitude and street address of the parking place</td></tr><tr><td>date</td><td>Date/string</td><td>The time at which the parking place has been added</td></tr><tr><td>status</td><td>string</td><td>The status of the parking place</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The added parking place</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/parkingplaces/{postcode}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/parkingplaces/{postcode} |
| Description | Retrieve all parking place from the specified municipality |
| Resource URI | /api/dashboard/parkingplaces/{postcode} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>number</td><td>The postcode of the municipality</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>List of the parking places</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/parkingplaces/{postcode}


| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/parkingplaces/{postcode} |
| Description | Add a new parking place in the specified municipality |
| Resource URI | /api/dashboard/parkingplaces/{postcode} |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>municipality</td><td>string</td><td>The identifier of the municipality</td></tr><tr><td>location</td><td>JSON</td><td>object containing the latitude, longitude and street address of the parking place</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>number</td><td>The postcode of the municipality</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The added parking place</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/parkingplaces/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/parkingplaces/{postcode}/{address} |
| Description | Retrieve a parking place from the specified municipality and street address |
| Resource URI | /api/dashboard/parkingplaces/{postcode}/{address} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>number</td><td>The postcode of the municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place</td></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The requested parking place</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### PUT /api/dashboard/parkingplaces/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | PUT /api/dashboard/parkingplaces/{postcode}/{address} |
| Description | Update a parking place from the specified municipality and street address |
| Resource URI | /api/dashboard/parkingplaces/{postcode}/{address} |
| Method | PUT |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>location</td><td>JSON</td><td>The new location for the parking place</td></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place to update</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The updated parking place</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |


### DELETE /api/dashboard/parkingplaces/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | DELETE /api/dashboard/parkingplaces/{postcode}/{address} |
| Description | Delete a parking place from the specified municipality and street address |
| Resource URI | /api/dashboard/parkingplaces/{postcode}/{address} |
| Method | DELETE |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place to update</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The deleted parking place</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/sensors/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/sensors/{postcode}/{address} |
| Description | Add a new sensor in the parking place located in the specified municipality at the specified street address |
| Resource URI | /api/dashboard/sensors/{postcode}/{address} |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>parkingplace</td><td>string</td><td>identifier of the parking place that will receive the sensor</td></tr><tr><td>ipAddress</td><td>string</td><td>IP Address of the controller to which the sensor is linked</td></tr><tr><td>position</td><td>number</td><td>In which side of the parking place the sensor is placed</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place to update</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON w/ cookie</td><td>The added sensor</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/sensors/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/sensors/{postcode}/{address} |
| Description | Retrieve all sensors from the specific parking place located in the specified municipality at the specified street address |
| Resource URI | /api/dashboard/sensors/{postcode}/{address} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place to update</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>List of retrieved sensors</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/sensors/{postcode}/{address}/{position}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/sensors/{postcode}/{address}/{position} |
| Description | Retrieve a single sensor from a specific position in the specific parking place located in the specified municipality and the specified street address |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place to update</td></tr><tr><td>position</td><td>number</td><td>The side of the parking place on which the sensor is placed</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The requested sensor</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### PUT /api/dashboard/sensors/{postcode}/{address}/{position}

| Parameters | Description |
| ---- | ---------- |
| Name | PUT /api/dashboard/sensors/{postcode}/{address}/{position} |
| Description | Update the specific sensor in the specific location at the specified parking place located in the specified municipality at the specified street address |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | PUT |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><tr><td>ipAddress</td><td>string</td><td>IP Address of the controller to which the sensor is linked</td></tr><tr><td>position</td><td>number</td><td>In which side of the parking place the sensor is placed</td></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place to update</td></tr><tr><td>position</td><td>number</td><td>The side of the parking place on which the sensor is placed</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The updated sensor</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### DELETE /api/dashboard/sensors/{postcode}/{address}/{position}

| Parameters | Description |
| ---- | ---------- |
| Name | DELETE /api/dashboard/sensors/{postcode}/{address}/{position} |
| Description | Remove the sensor from the specific parking place at the specified position located in the specified municipality at the specified street address |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | DELETE |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr><tr><td>address</td><td>string</td><td>The street address of the parking place to update</td></tr><tr><td>position</td><td>number</td><td>The side of the parking place on which the sensor is placed</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The deleted sensor</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/officers

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/officers |
| Description | Retrieve all police officers from a municipality |
| Resource URI | /api/dashboard/officers |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>detailed</td><td>boolean</td><td>Specify if the municipality id must be replaced with its name</td></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The list of officers</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/officers

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/officers |
| Description | Add a new police officer in a municipality |
| Resource URI | /api/dashboard/officers |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>name</td><td>string</td><td>The name of the police officer</td></tr></tr><td>email</td><td>string w/ format</td><td>The email of the police officer</td></tr></tr><td>password</td><td>string w/ constraints</td><td>The password of the police officer</td></tr></tr><td>badge</td><td>string</td><td>The badge identifying the police officer</td></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The added police officer</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/officers/{postcode}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/officers/{postcode} |
| Description | Retrieve all police officers from the explicitly specified municipality |
| Resource URI | /api/dashboard/officers/{postcode} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The list of police officers</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/officers/{postcode}

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/officers/{postcode} |
| Description | Add a new police officer in the explicitly specified municipality |
| Resource URI | /api/dashboard/officers/{postcode} |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>name</td><td>string</td><td>The name of the police officer</td></tr></tr><td>email</td><td>string w/ format</td><td>The email of the police officer</td></tr></tr><td>password</td><td>string w/ constraints</td><td>The password of the police officer</td></tr></tr><td>badge</td><td>string</td><td>The badge identifying the police officer</td></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The list of police officers</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/officers/{postcode}/{badge}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/officers/{postcode}/{badge} |
| Description | Retrieve a single police officer specified by its badge ID from the specified municipality |
| Resource URI | /api/dashboard/officers/{postcode}/{badge} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td><tr><td>badge</td><td>string</td><td>The badge referring a police officer</td></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The retrieved police officer</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### PUT /api/dashboard/officers/{postcode}/{badge}

| Parameters | Description |
| ---- | ---------- |
| Name | PUT /api/dashboard/officers/{postcode}/{badge} |
| Description | Update a single police officer specified by its badge ID from the specified municipality |
| Resource URI | /api/dashboard/officers/{postcode}/{badge} |
| Method | PUT |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>name</td><td>string</td><td>The name of the police officer</td></tr></tr><td>email</td><td>string w/ format</td><td>The email of the police officer</td></tr></tr><td>password</td><td>string w/ constraints</td><td>The password of the police officer</td></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td><tr><td>badge</td><td>string</td><td>The badge referring a police officer</td></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The updated police officer</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### DELETE /api/dashboard/officers/{postcode}/{badge}

| Parameters | Description |
| ---- | ---------- |
| Name | DELETE /api/dashboard/officers/{postcode}/{badge} |
| Description | Delete a single police officer specified by its badge ID from the specified municipality |
| Resource URI | /api/dashboard/officers/{postcode}/{badge} |
| Method | DELETE |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td><tr><td>badge</td><td>string</td><td>The badge referring a police officer</td></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The deleted police officer</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/tasks/officers/{postcode}/jobs

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/tasks/officers/{postcode}/jobs |
| Description | Retrieve all tasks assigned to police officers from the specified municipality |
| Resource URI | /api/dashboard/tasks/officers/{postcode}/jobs |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The list of tasks/jobs</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/tasks/officers/{postcode}/{badge}/job

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/tasks/officers/{postcode}/{badge}/job |
| Description | Assign a new task to a specific police officer from the specified municipality |
| Resource URI | /api/dashboard/tasks/officers/{postcode}/{badge}/job |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>address</td><td>string</td><td>The parking place in which the violation occurred</td></tr></tr><tr><td>date</td><td>Date/string</td><td>The date at which the violation occurred</td></tr></tr><tr><td>status</td><td>string</td><td>The status of the violation</td></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td><tr><td>badge</td><td>string</td><td>The badge referring a police officer</td></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The added task/job</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### GET /api/dashboard/tasks/officers/{postcode}/{badge}/jobs

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/tasks/officers/{postcode}/{badge}/jobs |
| Description | Retrieve all tasks assigned to a single police officer |
| Resource URI | /api/dashboard/tasks/officers/{postcode}/{badge}/jobs |
| Method | GET |
| Request Content Type |  |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>string</td><td>The postcode referring a municipality</td><tr><td>badge</td><td>string</td><td>The badge referring a police officer</td></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The list of tasks/jobs assigned to the police officer</td></tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/tasks/parkingplaces/update

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/tasks/parkingplaces/update |
| Description | Receive updates from a parking place |
| Resource URI | /api/dashboard/tasks/parkingplaces/update |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | <table><tr><td>application/text</td></tr><tr><td>application/json</td></tr></table> |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the sensor</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td></td>licensePlate<td></td>string<td></td>The license plate as recognized by the sensors</tr><tr><td>direction</td><td>string</td><td>Specified direction of the car, if entering or leaving the parking place</td></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>status</td><td>Legit car enters in the parking place</td></tr><tr><td>401 Unhauthorized</td><td>JSON</td><td>Unhauthorized vehicle entered the parking place, a JSON violation object is sent back</td></tr><tr><tr><td>304 Not Modified</td><td>string</td><td>Legit car leaves from an occupied parking place</td></tr><tr><tr><td>403 Forbidden</td><td>string</td><td>Text message warning the user it is not authorized to use the service</td></tr><tr><td>404 Not Found</td><td>string</td><td>Warning if unable to identify the municipality</td></tr><tr><td>500 Internal Server Error</td><td>string</td><td>Text message regarding all internal errors not caused by the request format</td></tr></table> |

### POST /api/dashboard/tasks/officers/resolve

| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/tasks/officers/resolve |
| Description | Let a police officer write the result of a violation resolution |
| Resource URI | /api/dashboard/tasks/officers/resolve |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | application/json |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>jobId</td><td>string</td><td>The id of the task/job the police officer has resolved</td></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td>The resolved violation</td></tr><tr><td>400 Bad Request</td><td>string</td><td>Text message regarding why the request is malformed, usually caused by missing data or malformed data in body</td></tr></table> |

### GET /

| Parameters | Description |
| ---- | ---------- |
| Name | GET / |
| Description | Retrieve the home page of the system |
| Resource URI | / |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/html |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>HTML</td><td>Retrieve the page</td></tr></table> |

### GET /request

| Parameters | Description |
| ---- | ---------- |
| Name | GET /request |
| Description | Retrieve the request page for booking parking places |
| Resource URI | /request |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/html |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td><td>HTML</td><td>Retrieve the page</td></tr></tr></table> |

### GET /route

| Parameters | Description |
| ---- | ---------- |
| Name | GET /route |
| Description | Retrieve the map route after payment successful |
| Resource URI | /route |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/html |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th></tr><td>startingLat</td><td>number</td><td>Latitude of the starting location</td></tr></tr><td>startingLng</td><td>number</td><td>Longitude of the starting location</td></tr></tr><td>targetLat</td><td>number</td><td>Latitude of the target location</td></tr></tr><td>targetLng</td><td>number</td><td>Longitude of the target location</td></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td><td>HTML</td><td>Retrieve the page</td></tr></tr></table> |

### GET /login

| Parameters | Description |
| ---- | ---------- |
| Name | GET /login |
| Description | Retrieve the login page from the system |
| Resource URI | /login |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/html |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td><td>HTML</td><td>Retrieve the page</td></tr></tr></table> |

### GET /register

| Parameters | Description |
| ---- | ---------- |
| Name | GET /register |
| Description | Retrieve the sign-up page from the system |
| Resource URI | /register |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/html |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td><td>HTML</td><td>Retrieve the page</td></tr></tr></table> |

### GET /dashboard

| Parameters | Description |
| ---- | ---------- |
| Name | GET /dashboard |
| Description | Retrieve the dashboard page from the system |
| Resource URI | /dashboard |
| Method | GET |
| Request Content Type |  |
| Response Content Type | application/html |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td><td>HTML</td><td>Retrieve the page</td></tr></tr></table> |


### Models

#### User

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string | The name of the user | Yes |
| email | string | The email of the user | Yes |
| password | string | The password of the user | Yes |
| date | Date | The registration date of the user | No |
| privileges | number | The level of permission | Yes |
| domain | string | The municipality of domain of the user | Yes |

#### Request

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| startingLocation | object | The pair lat,lng of the starting location | Yes |
| targetLocation | object | The pair lat,lng of the target location | Yes |
| duration | number | The amount of time the car will be parked | Yes |
| licensePlate | string | The license plate of the car that will park | Yes |
| assignedplace | object | Structure to contain the selected parking place nearest to the destination | No |
| date | Date | The date at which the request took place | Yes |
| status | string | The current status of the parking place | No |

#### Transaction

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object | The id of the transaction | Yes |
| intent | string | Paypal field about the intent | Yes |
| purchase_units | object | The purchased items and their price | Yes |
| payer | object | Information about the payer | Yes |
| create_time | Date | The date at which the transaction has been created | Yes |
| update_time | Date | The date of any update regarding this transaction (i.e. postponed payments) | No |
| links | object | Any link to be redirected to after payment | Yes |
| status | string | The current status of the transaction, pending, paid or cancelled | No |

#### Municipality

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string | The name of the municipality | Yes |
| province | string | The province of the municipality | Yes |
| region | string | The region of the municipality | Yes |
| postcode | string | The postcode of the municipality | Yes |
| location | object | Lat and lng pair of the location of the municipality | Yes |
| pricePerMinute | number | The price that municipality charges parking places | Yes |
| date | Date | The date at which the municipality has been added to the system | Yes |

#### ParkingPlace

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| municipality | string | The id of the municipality where the parking place is located | Yes |
| location | object | Lat,lng and street address of the parking place | Yes |
| date | Date | The date at which the parking place has been added to the system | Yes |
| status | string | The status of the parking place, if FREE of OCCUPIED | Yes |

#### Sensor

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| parkingplace | string | The id of the parking place where the sensor is installed | Yes |
| position | number | The side of the parking place where the sensor is located, 0 is for North side | Yes |
| ipAddress | string | The ip address of the controller of the sensor | Yes |
| update | object | Any possible update sent from the sensor | No |
| date | Date | The date at which the sensor has been added | Yes |
| status | string | The status of the sensor, if WORKING or needs maintenance | Yes |

#### PoliceOfficer

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| municipality | string | The id of the municipality where the police officer is located | Yes |
| name | string | The name of the police officer | Yes |
| email | string | The email of the police officer | Yes |
| password | string | The password of the police officer | Yes |
| badge | string | The badge of the police officer | Yes |
| date | Date | The date at which the police officer has been added to the municipality | Yes |
| status | string | Distinguish if the police officer is resolving a task/job or it's FREE | Yes |

#### Job

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| municipality | string | The id of the municipality under which the violation occurred | Yes |
| policeOfficer | string | The id of the dispatched police officer to solve the violation | Yes |
| parkingPlace | string | The id of the involved parking place | Yes |
| date | Date | The date when the violation occurred | Yes |
| status | string | The current status of the violation, if ON GOING or RESOLVED | Yes |