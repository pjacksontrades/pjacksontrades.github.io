# Get allowed domains

`GET /realm/domains`

Get the set of allowed domains configured in the organization for user
account email addresses.

As each Zulip user account is associated with an email address, organization
owners can [restrict new account creation (and email
changes)](/help/restrict-account-creation) to email addresses with these
domains.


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
    "result": "success",
    "msg": "",
    "domains": [
      {
        "domain": "example.com",
        "allow_subdomains": false
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `domains` (optional)
    Type: Array<RealmDomain>
    
    A list of objects containing details of each domain allowed
    for user account email addresses.
    
    
    Items:
      Reference: [RealmDomain](/api/models/realmdomain.md); Type: RealmDomain
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/realm/domains'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/domains', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/realm/domains')
print(response.text)
```
