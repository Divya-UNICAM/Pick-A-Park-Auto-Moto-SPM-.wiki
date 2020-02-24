# pick-a-park-api
[Specification JSON](/api-spec)

RESTful API for the Unicam SPM project "Pick-a-Park"

## Version: 1.0.0

**License:** ISC

### /api/users/register

#### POST
##### Summary:

/api/users/register

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/users/login

#### POST
##### Summary:

/api/users/login

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/users/delete

#### DELETE
##### Summary:

/api/users/delete

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/request

#### POST
##### Summary:

/api/request

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/pay

#### POST
##### Summary:

/api/pay

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/pay/success

#### GET
##### Summary:

/api/pay/success

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/pay/cancel

#### GET
##### Summary:

/api/pay/cancel

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/directions

#### GET
##### Summary:

/api/directions

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/place/autocomplete/{output}

#### GET
##### Summary:

/api/place/autocomplete/{output}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| output | path | The username and password of the logging user | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/place/distance

#### GET
##### Summary:

/api/place/distance

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/place/tracking

#### POST
##### Summary:

/api/place/tracking

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/municipalities

#### POST
##### Summary:

/api/dashboard/municipalities

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### GET
##### Summary:

/api/dashboard/municipalities

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### PUT
##### Summary:

/api/dashboard/municipalities

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/municipalities/tasks

#### GET
##### Summary:

/api/dashboard/municipalities/tasks

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/parkingplaces

#### GET
##### Summary:

/api/dashboard/parkingplaces

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### POST
##### Summary:

/api/dashboard/parkingplaces

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | The username and password of the logging user | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/parkingplaces/{postcode}

#### GET
##### Summary:

/api/dashboard/parkingplaces/{postcode}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### POST
##### Summary:

/api/dashboard/parkingplaces/{postcode}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| body | body | ............. | No | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/parkingplaces/{postcode}/{address}

#### GET
##### Summary:

/api/dashboard/parkingplaces/{postcode}/{address}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ,,,,, | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### PUT
##### Summary:

/api/dashboard/parkingplaces/{postcode}/{address}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ...... | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### DELETE
##### Summary:

/api/dashboard/parkingplaces/{postcode}/{address}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ............. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/sensors/{postcode}/{address}

#### POST
##### Summary:

/api/dashboard/sensors/{postcode}/{address}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ............. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### GET
##### Summary:

/api/dashboard/sensors/{postcode}/{address}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ............. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/sensors/{postcode}/{address}/{position}

#### GET
##### Summary:

/api/dashboard/sensors/{postcode}/{address}/{position}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ............. | Yes | string |
| position | path | ............. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### PUT
##### Summary:

/api/dashboard/sensors/{postcode}/{address}/{position}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ............. | Yes | string |
| position | path | ............. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### DELETE
##### Summary:

/api/dashboard/sensors/{postcode}/{address}/{position}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |
| address | path | ............. | Yes | string |
| position | path | ............. | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/officers

#### GET
##### Summary:

/api/dashboard/officers

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### POST
##### Summary:

/api/dashboard/officers

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/officers/{postcode}

#### GET
##### Summary:

/api/dashboard/officers/{postcode}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path | The username and password of the logging user | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### POST
##### Summary:

/api/dashboard/officers/{postcode}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/officers/{postcode}/{badge}

#### GET
##### Summary:

/api/dashboard/officers/{postcode}/{badge}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path |  | Yes | string |
| badge | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### PUT
##### Summary:

/api/dashboard/officers/{postcode}/{badge}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path |  | Yes | string |
| badge | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

#### DELETE
##### Summary:

/api/dashboard/officers/{postcode}/{badge}

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path |  | Yes | string |
| badge | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/tasksofficers/{postcode}/jobs

#### GET
##### Summary:

/api/dashboard/tasksofficers/{postcode}/jobs

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/tasks/officers/{postcode}/{badge}/job

#### POST
##### Summary:

/api/dashboard/tasks/officers/{postcode}/{badge}/job

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path |  | Yes | string |
| badge | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/tasks/officers/{postcode}/{badge}/jobs

#### GET
##### Summary:

/api/dashboard/tasks/officers/{postcode}/{badge}/jobs

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| postcode | path |  | Yes | string |
| badge | path |  | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/tasks/parkingplaces/update

#### POST
##### Summary:

/api/dashboard/tasks/parkingplaces/update

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /api/dashboard/tasks/officers/resolve

#### POST
##### Summary:

/api/dashboard/tasks/officers/resolve

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /

#### GET
##### Summary:

/

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /request

#### GET
##### Summary:

/request

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /route

#### GET
##### Summary:

/route

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /login

#### GET
##### Summary:

/login

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /register

#### GET
##### Summary:

/register

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### /dashboard

#### GET
##### Summary:

/dashboard

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User logged in successfully |

### Models


#### User

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | object |  | No |