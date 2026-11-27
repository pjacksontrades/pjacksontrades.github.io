# Add an allowed domain

`POST /realm/domains`

Add a domain to the set of allowed domains configured in the organization
for [user account email addresses](/help/restrict-account-creation).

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

Request body: application/x-www-form-urlencoded (required)

Type: object

- `domain` (required)
  Type: string
  
  The new domain.
  
  **Changes**: In Zulip 4.0 (feature level 63), the unnecessary
  JSON-encoding of this parameter was removed.
  
  
  Example:
  
  ```json
  "example.com"
  ```

- `allow_subdomains` (required)
  Type: boolean
  
  Whether subdomains are allowed for this domain.
  
  
  Example:
  
  ```json
  false
  ```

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
    "result": "success",
    "msg": "",
    "new_domain": [
      1,
      "example.com"
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `new_domain` (optional)
    Type: Array<integer | string>
    
    An array containing the ID of the newly added domain
    and the submitted domain name string.
    
    
    Items:
      Type: integer | string
      
      oneOf:
        Type: integer
      
        Type: string
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/realm/domains' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'domain=example.com&allow_subdomains=false'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/domains', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'domain=example.com&allow_subdomains=false',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/realm/domains',
    data='domain=example.com&allow_subdomains=false'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
