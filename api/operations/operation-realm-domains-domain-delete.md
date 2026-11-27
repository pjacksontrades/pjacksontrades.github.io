# Remove an allowed domain

`DELETE /realm/domains/{domain}`

Remove the specified domain from the set of allowed domains configured in
the organization for [user account email addresses](/help/restrict-account-creation).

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

- `domain` (path, string, required) - The domain to remove.

  Type: string
  
  Example:
  
  ```json
  "example.com"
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
curl -X DELETE 'https://example.zulipchat.com/api/v1/realm/domains/example.com'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/domains/example.com', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/realm/domains/example.com')
print(response.text)
```
