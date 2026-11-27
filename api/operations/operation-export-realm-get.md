# Get all data exports

`GET /export/realm`

Fetch all the public and standard [data exports][export-data]
of the organization.

**Changes**: Prior to Zulip 10.0 (feature level 304), only
public data exports could be fetched using this endpoint.

New in Zulip 2.1.

[export-data]: /help/export-your-organization#export-data-in-an-importable-format


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: any
  
  Example:
  
  ```json
  {
    "exports": [
      {
        "acting_user_id": 11,
        "deleted_timestamp": null,
        "export_type": "public",
        "export_time": 1722243168.134179,
        "export_url": "http://example.zulipchat.com/user_avatars/exports/2/FprbwiF0c_sCN0O-rf-ryFtc/zulip-export-example-2024-07-29-10-12-48-p6yuxc45.tar.gz",
        "id": 323,
        "failed_timestamp": null,
        "pending": false,
        "export_from_prior_server": false
      }
    ],
    "msg": "",
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `exports` (optional)
    Type: Array<RealmExport>
    
    An array of dictionaries where each dictionary contains
    details about a data export of the organization.
    
    
    Items:
      Reference: [RealmExport](/api/models/realmexport.md); Type: RealmExport
      
      Object containing details about a
      [data export](/help/export-your-organization).
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/export/realm'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/export/realm', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/export/realm')
print(response.text)
```
