# Unmute a user

`DELETE /users/me/muted_users/{muted_user_id}`

[Unmute a user](/help/mute-a-user#see-your-list-of-muted-users)
from the perspective of the requesting user.

**Changes**: New in Zulip 4.0 (feature level 48).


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

- `muted_user_id` (path, integer, required) - The ID of the user to mute/unmute.

**Changes**: Before Zulip 8.0 (feature level 188), bot users could not
be muted/unmuted, and specifying a bot user's ID returned an error response.

  Type: integer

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

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the user is nonexistent or inaccessible:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "No such user",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the user is not previously muted:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "User is not muted",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/users/me/muted_users/10'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/muted_users/10', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/users/me/muted_users/10')
print(response.text)
```
