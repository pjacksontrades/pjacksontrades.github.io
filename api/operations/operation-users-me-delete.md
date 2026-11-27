# Deactivate own user

`DELETE /users/me`

Deactivates the current user's account. See also the administrative endpoint for
[deactivating another user](/api/deactivate-user).

This endpoint is primarily useful to Zulip clients providing a user settings UI.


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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  If the current user is the only organization owner or only user in the
  organization, their account cannot be deactivated and an error response
  will be returned. The `is_last_owner` field in the error response
  indicates whether the user is the only owner (`true`) or the only user
  (`false`). The `entity` field in the error response is a internationalized
  string that notes if the current user is the only organization owner or
  the only user.
  
  An example JSON error response when the current user is the only
  organization owner in the organization:
  
  
  Example:
  
  ```json
  {
    "code": "CANNOT_DEACTIVATE_LAST_USER",
    "msg": "Cannot deactivate the only organization owner",
    "result": "error",
    "entity": "organization owner",
    "is_last_owner": true
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `entity` (required)
    Type: string
    
    An internationalized string that notes if the current user is the only
    organization owner or the only user in the organization.
    
  
  - `is_last_owner` (required)
    Type: boolean
    
    Whether the current user is the only organization owner (meaning there
    are other active users in the organization) or the only active user in the
    organization.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/users/me'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/users/me')
print(response.text)
```
