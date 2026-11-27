# Update the navigation view

`PATCH /navigation_views/{fragment}`

Update the details of an existing configured navigation view,
such as its name or whether it's pinned.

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

- `fragment` (path, string, required) - The unique URL hash of the navigation view to be updated.

This also serves as the identifier for the navigation view.

  Type: string

Request body: application/x-www-form-urlencoded (required)

Type: any

- `is_pinned` (optional)
  Type: boolean
  
  Determines whether the view is pinned (true) or hidden in
  the menu (false).
  
  
  Example:
  
  ```json
  true
  ```

- `name` (optional)
  Type: string
  
  The user-facing name for custom navigation views. Omit this
  field for built-in views.
  
  
  Example:
  
  ```json
  "Watched Phrases"
  ```

anyOf:
  Type: any

  Type: any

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
    "msg": ""
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

A typical failed JSON response for invalid parameters.


allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Built-in views cannot have a custom name",
    "result": "error"
  }
  ```

- 404: Not Found.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response when no navigation view
  exists with the provided fragment:
  
  
  Example:
  
  ```json
  {
    "code": "NOT_FOUND",
    "result": "error",
    "msg": "Navigation view does not exist."
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/navigation_views/narrow%2Fis%2Falerted'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/navigation_views/narrow%2Fis%2Falerted', {
  method: 'PATCH',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch('https://example.zulipchat.com/api/v1/navigation_views/narrow%2Fis%2Falerted')
print(response.text)
```
