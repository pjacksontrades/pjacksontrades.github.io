# Delete your profile picture

`DELETE /users/me/avatar`

Delete the current user's uploaded [profile picture](/help/change-your-profile-picture),
reverting to the organization's
[default style for profile pictures](/help/configure-default-profile-pictures).

This endpoint is idempotent: if the current user has not uploaded a
custom profile picture, the request succeeds without making any
changes.

In organizations that
[restrict profile picture changes](/help/restrict-profile-picture-changes),
only administrators can use this endpoint.

**Changes**: Prior to Zulip 12.0 (feature level 443), this endpoint
was not idempotent; calling it when the current user had not
uploaded a custom profile picture would still increment their
avatar version and send a redundant user update event to
clients.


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

Example:

```json
{
  "avatar_url": "/user_avatars/2/3a7bd3e2360a3d29eea436fcfb7e44c735d117c4.png",
  "msg": "",
  "result": "success"
}
```

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: any
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `avatar_url` (optional)
    Type: string
    
    The URL of the current user's profile picture, which
    now uses the organization's default style for profile
    pictures. Its format depends on whether that style is
    the default abstract design or Gravatar.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when a non-administrator attempts
  to change their profile picture in an organization that has
  disabled profile picture changes:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Avatar changes are disabled in this organization.",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/users/me/avatar'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/avatar', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/users/me/avatar')
print(response.text)
```
