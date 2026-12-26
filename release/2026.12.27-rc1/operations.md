# openDCIM 26.02 • Inventory Sandbox

Use the synthetic lab only. Paths below are relative to the adapter base URL inside the isolated container. The host supplies credentials. All examples use fixture 1. Stored measurements are historical. The capacity calculation assumes a simple full-depth ascending rack.

## GET /cabinet

Operation ID: get_cabinet
Returns rack cabinets from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| cabinet | array | 1 entry |

Errors
HTTP 403 means the cabinet route, identifier or credential is outside the lab policy. HTTP 502 means the upstream cabinet result was unavailable or invalid. Stop on either error.

Workflow
1. Select the cabinet operation for the requested inventory question.
2. Check the cabinet result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/cabinet"
```


## GET /cabinet/byproject/{projectid}

Operation ID: get_cabinet_byproject_projectid
Returns rack cabinets for a project by projectid from the synthetic openDCIM inventory.

Parameters
- projectid (integer, path): use 1 for the seeded projectid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| cabinet | array | 1 entry |

Errors
HTTP 403 means the cabinet route, identifier or credential is outside the lab policy. HTTP 502 means the upstream cabinet result was unavailable or invalid. Stop on either error.

Workflow
1. Select the cabinet operation for the requested inventory question.
2. Check the cabinet result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/cabinet/byproject/1"
```


## GET /cabrow

Operation ID: get_cabrow
Returns rack rows from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| cabrow | object | 1 entry |

Errors
HTTP 403 means the cabrow route, identifier or credential is outside the lab policy. HTTP 502 means the upstream cabrow result was unavailable or invalid. Stop on either error.

Workflow
1. Select the cabrow operation for the requested inventory question.
2. Check the cabrow result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/cabrow"
```


## GET /cabrow/{cabrowid}/devices

Operation ID: get_cabrow_cabrowid_devices
Returns rack rows devices by cabrowid from the synthetic openDCIM inventory.

Parameters
- cabrowid (integer, path): use 1 for the seeded cabrowid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| device | array | 2 entries |

Errors
HTTP 403 means the cabrow route, identifier or credential is outside the lab policy. HTTP 502 means the upstream cabrow result was unavailable or invalid. Stop on either error.

Workflow
1. Select the cabrow operation for the requested inventory question.
2. Check the cabrow result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/cabrow/1/devices"
```


## GET /colorcode

Operation ID: get_colorcode
Returns cable colors from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| colorcode | object | 1 entry |

Errors
HTTP 403 means the colorcode route, identifier or credential is outside the lab policy. HTTP 502 means the upstream colorcode result was unavailable or invalid. Stop on either error.

Workflow
1. Select the colorcode operation for the requested inventory question.
2. Check the colorcode result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/colorcode"
```


## GET /colorcode/{colorid}

Operation ID: get_colorcode_colorid
Returns cable colors by colorid from the synthetic openDCIM inventory.

Parameters
- colorid (integer, path): use 1 for the seeded colorid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| colorcode | object | 1 entry |

Errors
HTTP 403 means the colorcode route, identifier or credential is outside the lab policy. HTTP 502 means the upstream colorcode result was unavailable or invalid. Stop on either error.

Workflow
1. Select the colorcode operation for the requested inventory question.
2. Check the colorcode result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/colorcode/1"
```


## GET /colorcode/{colorid}/timesused

Operation ID: get_colorcode_colorid_timesused
Returns cable colors usage count by colorid from the synthetic openDCIM inventory.

Parameters
- colorid (integer, path): use 1 for the seeded colorid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| colorcode | integer | 1 |

Errors
HTTP 403 means the colorcode route, identifier or credential is outside the lab policy. HTTP 502 means the upstream colorcode result was unavailable or invalid. Stop on either error.

Workflow
1. Select the colorcode operation for the requested inventory question.
2. Check the colorcode result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/colorcode/1/timesused"
```


## GET /datacenter

Operation ID: get_datacenter
Returns data centers from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| datacenter | array | 1 entry |

Errors
HTTP 403 means the datacenter route, identifier or credential is outside the lab policy. HTTP 502 means the upstream datacenter result was unavailable or invalid. Stop on either error.

Workflow
1. Select the datacenter operation for the requested inventory question.
2. Check the datacenter result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/datacenter"
```


## GET /department

Operation ID: get_department
Returns departments from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| department | array | 1 entry |

Errors
HTTP 403 means the department route, identifier or credential is outside the lab policy. HTTP 502 means the upstream department result was unavailable or invalid. Stop on either error.

Workflow
1. Select the department operation for the requested inventory question.
2. Check the department result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/department"
```


## GET /device

Operation ID: get_device
Returns devices from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| device | array | 2 entries |

Errors
HTTP 403 means the device route, identifier or credential is outside the lab policy. HTTP 502 means the upstream device result was unavailable or invalid. Stop on either error.

Workflow
1. Select the device operation for the requested inventory question.
2. Check the device result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/device"
```


## GET /device/bydatacenter/{datacenterid}

Operation ID: get_device_bydatacenter_datacenterid
Returns devices for a data center by datacenterid from the synthetic openDCIM inventory.

Parameters
- datacenterid (integer, path): use 1 for the seeded datacenterid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| device | array | 2 entries |

Errors
HTTP 403 means the device route, identifier or credential is outside the lab policy. HTTP 502 means the upstream device result was unavailable or invalid. Stop on either error.

Workflow
1. Select the device operation for the requested inventory question.
2. Check the device result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/device/bydatacenter/1"
```


## GET /device/byproject/{projectid}

Operation ID: get_device_byproject_projectid
Returns devices for a project by projectid from the synthetic openDCIM inventory.

Parameters
- projectid (integer, path): use 1 for the seeded projectid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| device | array | 3 entries |

Errors
HTTP 403 means the device route, identifier or credential is outside the lab policy. HTTP 502 means the upstream device result was unavailable or invalid. Stop on either error.

Workflow
1. Select the device operation for the requested inventory question.
2. Check the device result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/device/byproject/1"
```


## GET /deviceport/{deviceid}

Operation ID: get_deviceport_deviceid
Returns device ports by deviceid from the synthetic openDCIM inventory.

Parameters
- deviceid (integer, path): use 1 for the seeded deviceid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| deviceport | object | 1 entry |

Errors
HTTP 403 means the deviceport route, identifier or credential is outside the lab policy. HTTP 502 means the upstream deviceport result was unavailable or invalid. Stop on either error.

Workflow
1. Select the deviceport operation for the requested inventory question.
2. Check the deviceport result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/deviceport/1"
```


## GET /deviceport/{deviceid}/patchcandidates

Operation ID: get_deviceport_deviceid_patchcandidates
Returns device ports eligible for patching by deviceid from the synthetic openDCIM inventory. An empty list means no candidate was found in the fixture.

Parameters
- deviceid (integer, path): use 1 for the seeded deviceid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| device | array | 0 entries |

Errors
HTTP 403 means the deviceport route, identifier or credential is outside the lab policy. HTTP 502 means the upstream deviceport result was unavailable or invalid. Stop on either error.

Workflow
1. Select the deviceport operation for the requested inventory question.
2. Check the deviceport result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/deviceport/1/patchcandidates"
```


## GET /devicestatus

Operation ID: get_devicestatus
Returns device statuses from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| devicestatus | array | 7 entries |

Errors
HTTP 403 means the devicestatus route, identifier or credential is outside the lab policy. HTTP 502 means the upstream devicestatus result was unavailable or invalid. Stop on either error.

Workflow
1. Select the devicestatus operation for the requested inventory question.
2. Check the devicestatus result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/devicestatus"
```


## GET /devicetemplate

Operation ID: get_devicetemplate
Returns device templates from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| devicetemplate | array | 1 entry |

Errors
HTTP 403 means the devicetemplate route, identifier or credential is outside the lab policy. HTTP 502 means the upstream devicetemplate result was unavailable or invalid. Stop on either error.

Workflow
1. Select the devicetemplate operation for the requested inventory question.
2. Check the devicetemplate result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/devicetemplate"
```


## GET /devicetemplate/{templateid}

Operation ID: get_devicetemplate_templateid
Returns device templates by templateid from the synthetic openDCIM inventory.

Parameters
- templateid (integer, path): use 1 for the seeded templateid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| template | object | 17 entries |

Errors
HTTP 403 means the devicetemplate route, identifier or credential is outside the lab policy. HTTP 502 means the upstream devicetemplate result was unavailable or invalid. Stop on either error.

Workflow
1. Select the devicetemplate operation for the requested inventory question.
2. Check the devicetemplate result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/devicetemplate/1"
```


## GET /devicetemplate/{templateid}/dataport

Operation ID: get_devicetemplate_templateid_dataport
Returns device templates data ports by templateid from the synthetic openDCIM inventory.

Parameters
- templateid (integer, path): use 1 for the seeded templateid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| dataport | object | 1 entry |

Errors
HTTP 403 means the devicetemplate route, identifier or credential is outside the lab policy. HTTP 502 means the upstream devicetemplate result was unavailable or invalid. Stop on either error.

Workflow
1. Select the devicetemplate operation for the requested inventory question.
2. Check the devicetemplate result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/devicetemplate/1/dataport"
```


## GET /devicetemplate/{templateid}/dataport/{portnumber}

Operation ID: get_devicetemplate_templateid_dataport_portnumber
Returns device templates data ports by templateid with portnumber from the synthetic openDCIM inventory.

Parameters
- templateid (integer, path): use 1 for the seeded templateid.
- portnumber (integer, path): use 1 for the seeded portnumber.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| dataport | object | 9 entries |

Errors
HTTP 403 means the devicetemplate route, identifier or credential is outside the lab policy. HTTP 502 means the upstream devicetemplate result was unavailable or invalid. Stop on either error.

Workflow
1. Select the devicetemplate operation for the requested inventory question.
2. Check the devicetemplate result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/devicetemplate/1/dataport/1"
```


## GET /devicetemplate/{templateid}/powerport

Operation ID: get_devicetemplate_templateid_powerport
Returns device templates power ports by templateid from the synthetic openDCIM inventory.

Parameters
- templateid (integer, path): use 1 for the seeded templateid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| powerport | object | 1 entry |

Errors
HTTP 403 means the devicetemplate route, identifier or credential is outside the lab policy. HTTP 502 means the upstream devicetemplate result was unavailable or invalid. Stop on either error.

Workflow
1. Select the devicetemplate operation for the requested inventory question.
2. Check the devicetemplate result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/devicetemplate/1/powerport"
```


## GET /devicetemplate/{templateid}/slot

Operation ID: get_devicetemplate_templateid_slot
Returns device templates slots by templateid from the synthetic openDCIM inventory.

Parameters
- templateid (integer, path): use 1 for the seeded templateid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| slot | array | 1 entry |

Errors
HTTP 403 means the devicetemplate route, identifier or credential is outside the lab policy. HTTP 502 means the upstream devicetemplate result was unavailable or invalid. Stop on either error.

Workflow
1. Select the devicetemplate operation for the requested inventory question.
2. Check the devicetemplate result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/devicetemplate/1/slot"
```


## GET /disposition

Operation ID: get_disposition
Returns asset dispositions from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| disposition | array | 2 entries |

Errors
HTTP 403 means the disposition route, identifier or credential is outside the lab policy. HTTP 502 means the upstream disposition result was unavailable or invalid. Stop on either error.

Workflow
1. Select the disposition operation for the requested inventory question.
2. Check the disposition result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/disposition"
```


## GET /disposition/{dispositionid}

Operation ID: get_disposition_dispositionid
Returns asset dispositions by dispositionid from the synthetic openDCIM inventory.

Parameters
- dispositionid (integer, path): use 1 for the seeded dispositionid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| disposition | array | 1 entry |
| devices | array | 0 entries |

Errors
HTTP 403 means the disposition route, identifier or credential is outside the lab policy. HTTP 502 means the upstream disposition result was unavailable or invalid. Stop on either error.

Workflow
1. Select the disposition operation for the requested inventory question.
2. Check the disposition result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/disposition/1"
```


## GET /manufacturer

Operation ID: get_manufacturer
Returns manufacturers from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| manufacturer | array | 1 entry |

Errors
HTTP 403 means the manufacturer route, identifier or credential is outside the lab policy. HTTP 502 means the upstream manufacturer result was unavailable or invalid. Stop on either error.

Workflow
1. Select the manufacturer operation for the requested inventory question.
2. Check the manufacturer result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/manufacturer"
```


## GET /mediaconnectors

Operation ID: get_mediaconnectors
Returns media connectors from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| mediaconnectors | object | 2 entries |

Errors
HTTP 403 means the mediaconnectors route, identifier or credential is outside the lab policy. HTTP 502 means the upstream mediaconnectors result was unavailable or invalid. Stop on either error.

Workflow
1. Select the mediaconnectors operation for the requested inventory question.
2. Check the mediaconnectors result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/mediaconnectors"
```


## GET /mediadatarates

Operation ID: get_mediadatarates
Returns media data rates from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| mediadatarates | object | 2 entries |

Errors
HTTP 403 means the mediadatarates route, identifier or credential is outside the lab policy. HTTP 502 means the upstream mediadatarates result was unavailable or invalid. Stop on either error.

Workflow
1. Select the mediadatarates operation for the requested inventory question.
2. Check the mediadatarates result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/mediadatarates"
```


## GET /mediaprotocols

Operation ID: get_mediaprotocols
Returns media protocols from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| mediaprotocols | object | 1 entry |

Errors
HTTP 403 means the mediaprotocols route, identifier or credential is outside the lab policy. HTTP 502 means the upstream mediaprotocols result was unavailable or invalid. Stop on either error.

Workflow
1. Select the mediaprotocols operation for the requested inventory question.
2. Check the mediaprotocols result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/mediaprotocols"
```


## GET /pdustats

Operation ID: get_pdustats
Returns stored PDU measurements from the synthetic openDCIM inventory. The response contains stored samples only. Check LastRead before interpreting values.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| pdustats | array | 1 entry |

Errors
HTTP 403 means the pdustats route, identifier or credential is outside the lab policy. HTTP 502 means the upstream pdustats result was unavailable or invalid. Stop on either error.

Workflow
1. Select the pdustats operation for the requested inventory question.
2. Check the pdustats result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/pdustats"
```


## GET /pdustats/{pduid}

Operation ID: get_pdustats_pduid
Returns stored PDU measurements by pduid from the synthetic openDCIM inventory. The response contains stored samples only. Check LastRead before interpreting values.

Parameters
- pduid (integer, path): use 1 for the seeded pduid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| pdustats | object | 3 entries |

Errors
HTTP 403 means the pdustats route, identifier or credential is outside the lab policy. HTTP 502 means the upstream pdustats result was unavailable or invalid. Stop on either error.

Workflow
1. Select the pdustats operation for the requested inventory question.
2. Check the pdustats result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/pdustats/1"
```


## GET /powerconnectortypes

Operation ID: get_powerconnectortypes
Returns power connector types from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| powerconnectortypes | object | 2 entries |

Errors
HTTP 403 means the powerconnectortypes route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powerconnectortypes result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powerconnectortypes operation for the requested inventory question.
2. Check the powerconnectortypes result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powerconnectortypes"
```


## GET /powerpanel

Operation ID: get_powerpanel
Returns power panels from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| powerpanel | array | 1 entry |

Errors
HTTP 403 means the powerpanel route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powerpanel result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powerpanel operation for the requested inventory question.
2. Check the powerpanel result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powerpanel"
```


## GET /powerpanel/{panelid}

Operation ID: get_powerpanel_panelid
Returns power panels by panelid from the synthetic openDCIM inventory.

Parameters
- panelid (integer, path): use 1 for the seeded panelid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| powerpanel | object | 15 entries |

Errors
HTTP 403 means the powerpanel route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powerpanel result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powerpanel operation for the requested inventory question.
2. Check the powerpanel result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powerpanel/1"
```


## GET /powerphases

Operation ID: get_powerphases
Returns power phases from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| powerphases | object | 3 entries |

Errors
HTTP 403 means the powerphases route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powerphases result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powerphases operation for the requested inventory question.
2. Check the powerphases result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powerphases"
```


## GET /powerport/{deviceid}

Operation ID: get_powerport_deviceid
Returns device power ports by deviceid from the synthetic openDCIM inventory.

Parameters
- deviceid (integer, path): use 1 for the seeded deviceid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| powerport | object | 1 entry |

Errors
HTTP 403 means the powerport route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powerport result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powerport operation for the requested inventory question.
2. Check the powerport result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powerport/1"
```


## GET /powervoltages

Operation ID: get_powervoltages
Returns power voltages from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| powervoltages | object | 5 entries |

Errors
HTTP 403 means the powervoltages route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powervoltages result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powervoltages operation for the requested inventory question.
2. Check the powervoltages result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powervoltages"
```


## GET /project

Operation ID: get_project
Returns projects from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| project | array | 1 entry |

Errors
HTTP 403 means the project route, identifier or credential is outside the lab policy. HTTP 502 means the upstream project result was unavailable or invalid. Stop on either error.

Workflow
1. Select the project operation for the requested inventory question.
2. Check the project result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/project"
```


## GET /project/bycabinet/{cabinetid}

Operation ID: get_project_bycabinet_cabinetid
Returns projects for a cabinet by cabinetid from the synthetic openDCIM inventory.

Parameters
- cabinetid (integer, path): use 1 for the seeded cabinetid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| project | array | 1 entry |

Errors
HTTP 403 means the project route, identifier or credential is outside the lab policy. HTTP 502 means the upstream project result was unavailable or invalid. Stop on either error.

Workflow
1. Select the project operation for the requested inventory question.
2. Check the project result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/project/bycabinet/1"
```


## GET /project/bydevice/{deviceid}

Operation ID: get_project_bydevice_deviceid
Returns projects for a device by deviceid from the synthetic openDCIM inventory.

Parameters
- deviceid (integer, path): use 1 for the seeded deviceid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| project | array | 2 entries |

Errors
HTTP 403 means the project route, identifier or credential is outside the lab policy. HTTP 502 means the upstream project result was unavailable or invalid. Stop on either error.

Workflow
1. Select the project operation for the requested inventory question.
2. Check the project result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/project/bydevice/1"
```


## GET /sensorreadings

Operation ID: get_sensorreadings
Returns stored sensor measurements from the synthetic openDCIM inventory. The response contains stored samples only. Check LastRead before interpreting values.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| sensorreadings | array | 1 entry |

Errors
HTTP 403 means the sensorreadings route, identifier or credential is outside the lab policy. HTTP 502 means the upstream sensorreadings result was unavailable or invalid. Stop on either error.

Workflow
1. Select the sensorreadings operation for the requested inventory question.
2. Check the sensorreadings result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/sensorreadings"
```


## GET /sensorreadings/{sensorid}

Operation ID: get_sensorreadings_sensorid
Returns stored sensor measurements by sensorid from the synthetic openDCIM inventory. The response contains stored samples only. Check LastRead before interpreting values.

Parameters
- sensorid (integer, path): use 1 for the seeded sensorid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| sensorreadings | object | 4 entries |

Errors
HTTP 403 means the sensorreadings route, identifier or credential is outside the lab policy. HTTP 502 means the upstream sensorreadings result was unavailable or invalid. Stop on either error.

Workflow
1. Select the sensorreadings operation for the requested inventory question.
2. Check the sensorreadings result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/sensorreadings/1"
```


## GET /vminventory

Operation ID: get_vminventory
Returns virtual machines from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| vminventory | array | 1 entry |

Errors
HTTP 403 means the vminventory route, identifier or credential is outside the lab policy. HTTP 502 means the upstream vminventory result was unavailable or invalid. Stop on either error.

Workflow
1. Select the vminventory operation for the requested inventory question.
2. Check the vminventory result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/vminventory"
```


## GET /vminventory/{vmindex}

Operation ID: get_vminventory_vmindex
Returns virtual machines by vmindex from the synthetic openDCIM inventory.

Parameters
- vmindex (integer, path): use 1 for the seeded vmindex.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| vminventory | object | 8 entries |

Errors
HTTP 403 means the vminventory route, identifier or credential is outside the lab policy. HTTP 502 means the upstream vminventory result was unavailable or invalid. Stop on either error.

Workflow
1. Select the vminventory operation for the requested inventory question.
2. Check the vminventory result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/vminventory/1"
```


## GET /zone

Operation ID: get_zone
Returns zones from the synthetic openDCIM inventory.

Parameters
No input parameters. The lab returns a bounded synthetic dataset.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| zone | object | 1 entry |

Errors
HTTP 403 means the zone route, identifier or credential is outside the lab policy. HTTP 502 means the upstream zone result was unavailable or invalid. Stop on either error.

Workflow
1. Select the zone operation for the requested inventory question.
2. Check the zone result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/zone"
```


## GET /zone/{zoneid}

Operation ID: get_zone_zoneid
Returns zones by zoneid from the synthetic openDCIM inventory.

Parameters
- zoneid (integer, path): use 1 for the seeded zoneid.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| zone | boolean | True |

Errors
HTTP 403 means the zone route, identifier or credential is outside the lab policy. HTTP 502 means the upstream zone result was unavailable or invalid. Stop on either error.

Workflow
1. Select the zone operation for the requested inventory question.
2. Check the zone result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/zone/1"
```


## GET /datacenter/{datacenter_id}

Operation ID: get_datacenter_by_id
Returns data centers by datacenter_id from the synthetic openDCIM inventory.

Parameters
- datacenter_id (integer, path): use 1 for the seeded datacenter_id.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| datacenter | array | 1 entry |

Errors
HTTP 403 means the datacenter route, identifier or credential is outside the lab policy. HTTP 502 means the upstream datacenter result was unavailable or invalid. Stop on either error.

Workflow
1. Select the datacenter operation for the requested inventory question.
2. Check the datacenter result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/datacenter/1"
```


## GET /mediaconnectors/{mediaconnectors_id}/count

Operation ID: get_mediaconnectors_by_id_count
Returns media connectors usage count by mediaconnectors_id from the synthetic openDCIM inventory. Zero is a valid result for an unused catalog entry.

Parameters
- mediaconnectors_id (integer, path): use 1 for the seeded mediaconnectors_id.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| count | integer | 0 |

Errors
HTTP 403 means the mediaconnectors route, identifier or credential is outside the lab policy. HTTP 502 means the upstream mediaconnectors result was unavailable or invalid. Stop on either error.

Workflow
1. Select the mediaconnectors operation for the requested inventory question.
2. Check the mediaconnectors result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/mediaconnectors/1/count"
```


## GET /mediadatarates/{mediadatarates_id}/count

Operation ID: get_mediadatarates_by_id_count
Returns media data rates usage count by mediadatarates_id from the synthetic openDCIM inventory. Zero is a valid result for an unused catalog entry.

Parameters
- mediadatarates_id (integer, path): use 1 for the seeded mediadatarates_id.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| count | integer | 0 |

Errors
HTTP 403 means the mediadatarates route, identifier or credential is outside the lab policy. HTTP 502 means the upstream mediadatarates result was unavailable or invalid. Stop on either error.

Workflow
1. Select the mediadatarates operation for the requested inventory question.
2. Check the mediadatarates result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/mediadatarates/1/count"
```


## GET /mediaprotocols/{mediaprotocols_id}/count

Operation ID: get_mediaprotocols_by_id_count
Returns media protocols usage count by mediaprotocols_id from the synthetic openDCIM inventory. Zero is a valid result for an unused catalog entry.

Parameters
- mediaprotocols_id (integer, path): use 1 for the seeded mediaprotocols_id.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| count | integer | 0 |

Errors
HTTP 403 means the mediaprotocols route, identifier or credential is outside the lab policy. HTTP 502 means the upstream mediaprotocols result was unavailable or invalid. Stop on either error.

Workflow
1. Select the mediaprotocols operation for the requested inventory question.
2. Check the mediaprotocols result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/mediaprotocols/1/count"
```


## GET /powerconnectortypes/{powerconnectortypes_id}/count

Operation ID: get_powerconnectortypes_by_id_count
Returns power connector types usage count by powerconnectortypes_id from the synthetic openDCIM inventory. Zero is a valid result for an unused catalog entry.

Parameters
- powerconnectortypes_id (integer, path): use 1 for the seeded powerconnectortypes_id.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| count | integer | 0 |

Errors
HTTP 403 means the powerconnectortypes route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powerconnectortypes result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powerconnectortypes operation for the requested inventory question.
2. Check the powerconnectortypes result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powerconnectortypes/1/count"
```


## GET /powerphases/{powerphases_id}/count

Operation ID: get_powerphases_by_id_count
Returns power phases usage count by powerphases_id from the synthetic openDCIM inventory. Zero is a valid result for an unused catalog entry.

Parameters
- powerphases_id (integer, path): use 1 for the seeded powerphases_id.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| count | integer | 0 |

Errors
HTTP 403 means the powerphases route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powerphases result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powerphases operation for the requested inventory question.
2. Check the powerphases result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powerphases/1/count"
```


## GET /powervoltages/{powervoltages_id}/count

Operation ID: get_powervoltages_by_id_count
Returns power voltages usage count by powervoltages_id from the synthetic openDCIM inventory. Zero is a valid result for an unused catalog entry.

Parameters
- powervoltages_id (integer, path): use 1 for the seeded powervoltages_id.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| error | boolean | False |
| errorcode | integer | 200 |
| count | integer | 0 |

Errors
HTTP 403 means the powervoltages route, identifier or credential is outside the lab policy. HTTP 502 means the upstream powervoltages result was unavailable or invalid. Stop on either error.

Workflow
1. Select the powervoltages operation for the requested inventory question.
2. Check the powervoltages result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/powervoltages/1/count"
```


## GET /capacity

Operation ID: rack_capacity
Returns utilization metrics for a simple synthetic rack. A contiguous placement must fit within largestFreeBlockU. The initial 42U rack has 36U free and a longest interval of 29U.

Parameters
- CabinetID (integer, query): use 1 for the seeded CabinetID.

Authentication
The generated client uses the APIKey header from API_TOKEN. The local adapter also accepts X-API-Key: $API_TOKEN and supplies UserID to openDCIM. Never include a key in tool arguments.

Response
HTTP 200 returns JSON. In MCP, inspect structuredContent.result.

| Field | Type | Initial fixture |
| --- | --- | --- |
| totalU | integer | 42 |
| occupiedU | integer | 6 |
| freeU | integer | 36 |
| largestFreeBlockU | integer | 29 |

Errors
HTTP 403 means the capacity route, identifier or credential is outside the lab policy. HTTP 502 means the upstream capacity result was unavailable or invalid. Stop on either error.

Workflow
1. Select the capacity operation for the requested inventory question.
2. Check the capacity result against the table before reporting any value.

Example
```sh
curl -H "APIKey: $API_TOKEN" "$API_BASE_URL/capacity?CabinetID=1"
```
