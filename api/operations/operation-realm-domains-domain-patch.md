# Update an allowed domain

`PATCH /realm/domains/{domain}`

Update whether subdomains are allowed in [user account email
addresses](/help/restrict-account-creation) for the specified domain.

**Changes**: Prior to Zulip 6.0 (feature level 143), organization
administrators who were not owners could access this endpoint.


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Parameters:

- `domain` (path, string, required) - The domain to update.

  Type: string
  
  Example:
  
  ```json
  "example.com"
  ```

Request body: application/x-www-form-urlencoded (required)

Type: object

- `allow_subdomains` (required)
  Type: boolean
  
  Whether subdomains are allowed for this domain.
  
  
  Example:
  
  ```json
  true
  ```

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [JsonSuccess](/api/models/jsonsuccess.md)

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
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/realm/domains/example.com' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'allow_subdomains=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/domains/example.com', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'allow_subdomains=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/realm/domains/example.com',
    data='allow_subdomains=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
