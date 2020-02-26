# pick-a-park-api
[Specification JSON](/api-spec)

RESTful API for the Unicam SPM project "Pick-a-Park"

## Version: 1.0.0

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
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr><td>'Cookie'</td><td>string</td><td>auth_token</td></tr></tr></table> |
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
#### This service is deprecated, see [POST /api/pay](#post-apipay)

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/directions |
| Resource URI | /api/directions |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |


### <del>GET /api/place/autocomplete/</del>{output}
#### This service has been replaced by Google Maps Autocomplete

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/place/autocomplete/{output} |
| Resource URI | /api/place/autocomplete/{output} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |

### <del>GET /api/place/distance</del>
#### This service has been converted into a function and used in the request

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/place/distance |
| Resource URI | /api/place/distance |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |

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
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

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
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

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
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>detailed</td><td>boolean</td><td>Specify if the municipality postcode must be replaced with its name</td></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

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
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/parkingplaces/{postcode}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/parkingplaces/{postcode} |
| Description | Retrieve all parking place from the specified municipality |
| Resource URI | /api/dashboard/parkingplaces/{postcode} |
| Method | GET |
| Request Content Type |  |
| Response Content Type | ---- |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>postcode</td><td>number</td><td>The postcode of the municipality</td></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### POST /api/dashboard/parkingplaces/{postcode}


| Parameters | Description |
| ---- | ---------- |
| Name | POST /api/dashboard/parkingplaces/{postcode} |
| Description | Add a new parking place in the specified municipality |
| Resource URI | /api/dashboard/parkingplaces/{postcode} |
| Method | POST |
| Request Content Type | application/json |
| Response Content Type | ---- |
| Request header | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr><td>'Cookie'</td><td>string</td><td>Token authorization of the user and domain</td></tr></table> |
| Request body | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameter</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/parkingplaces/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | GET /api/dashboard/parkingplaces/{postcode}/{address} |
| Description | Retrieve a parking place from the specified municipality and street address |
| Resource URI | /api/dashboard/parkingplaces/{postcode}/{address} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### PUT /api/dashboard/parkingplaces/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/parkingplaces/{postcode}/{address} |
| Resource URI | /api/dashboard/parkingplaces/{postcode}/{address} |
| Method | PUT |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

#### DELETE
##### Summary:

### DELETE /api/dashboard/parkingplaces/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/parkingplaces/{postcode}/{address} |
| Resource URI | /api/dashboard/parkingplaces/{postcode}/{address} |
| Method | DELETE |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### POST /api/dashboard/sensors/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address} |
| Method | POST |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/sensors/{postcode}/{address}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/sensors/{postcode}/{address}/{position}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### PUT /api/dashboard/sensors/{postcode}/{address}/{position}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | PUT |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### DELETE /api/dashboard/sensors/{postcode}/{address}/{position}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | DELETE |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/officers

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/officers |
| Resource URI | /api/dashboard/officers |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### POST /api/dashboard/officers

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/officers |
| Resource URI | /api/dashboard/officers |
| Method | POST |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/officers/{postcode}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/officers/{postcode} |
| Resource URI | /api/dashboard/officers/{postcode} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### POST /api/dashboard/officers/{postcode}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/officers/{postcode} |
| Resource URI | /api/dashboard/officers/{postcode} |
| Method | POST |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/officers/{postcode}/{badge}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/officers/{postcode}/{badge} |
| Resource URI | /api/dashboard/officers/{postcode}/{badge} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### PUT /api/dashboard/officers/{postcode}/{badge}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/officers/{postcode}/{badge} |
| Resource URI | /api/dashboard/officers/{postcode}/{badge} |
| Method | PUT |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### DELETE /api/dashboard/officers/{postcode}/{badge}

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/officers/{postcode}/{badge} |
| Resource URI | /api/dashboard/officers/{postcode}/{badge} |
| Method | DELETE |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/tasks/officers/{postcode}/jobs

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### POST /api/dashboard/tasks/officers/{postcode}/{badge}/job

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | POST |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /api/dashboard/tasks/officers/{postcode}/{badge}/jobs

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### POST /api/dashboard/tasks/parkingplaces/update

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | POST |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### POST /api/dashboard/tasks/officers/resolve

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | POST |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr></tr><td>200 OK</td><td>JSON</td><td></td></tr><tr><td>403 Forbidden</td><td>string</td><td></td></tr><tr><td>404 Not Found</td><td>string</td><td></td></tr><tr><td>500 Internal Server Error</td><td>string</td><td></td></tr></table> |

### GET /request

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td></tr></tr></table> |

### GET /route

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td></tr></tr></table> |

### GET /login

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td></tr></tr></table> |

### GET /register

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td></tr></tr></table> |

### GET /dashboard

| Parameters | Description |
| ---- | ---------- |
| Name | Sign-up service for users |
| Description | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Resource URI | /api/dashboard/sensors/{postcode}/{address}/{position} |
| Method | GET |
| Request Content Type | ----- |
| Response Content Type | ---- |
| Request body | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Path parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Query parameters | <table><tr><th>Parameters</th><th>Type</th><th>Description</th><tr></tr></tr></table> |
| Response body | <table><tr><th>HTTP Status code</th><th>Type</th><th>Description</th><tr><td>200 OK</td></tr></tr></table> |


### Models

#### User

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |

#### Request

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |

#### Transaction

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |

#### Municipality

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |

#### ParkingPlace

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |

#### Sensor

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |

#### PoliceOfficer

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |

#### Job

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |