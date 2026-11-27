# Remove a navigation view

`DELETE /navigation_views/{fragment}`

Remove a navigation view.

**Changes**: New in Zulip 11.0 (feature level 390).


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

- `fragment` (path, string, required) - The unique URL hash of the navigation view to be removed.

This also serves as the identifier for the navigation view.

  Type: string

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

- 404: Not Found.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for when no navigation
  view exists with the provided fragment:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "result": "error",
    "msg": "Navigation view does not exist."
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/navigation_views/narrow%2Fis%2Falerted'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/navigation_views/narrow%2Fis%2Falerted', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/navigation_views/narrow%2Fis%2Falerted')
print(response.text)
```
