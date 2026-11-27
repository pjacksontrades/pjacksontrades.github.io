# Upload your profile picture

`POST /users/me/avatar`

Upload a new [profile picture](/help/change-your-profile-picture)
for the current user.

The maximum allowed file size is available in the `max_avatar_file_size_mib`
field in the [`POST /register`](/api/register-queue) response.

In organizations that
[restrict profile picture changes](/help/restrict-profile-picture-changes),
only administrators can use this endpoint.


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Request body: multipart/form-data (required)

Type: object

- `file` (required)
  Type: string, binary
  
  Example:
  
  ```json
  "zerver/tests/images/img.png"
  ```

Additional properties: false

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Example:

```json
{
  "avatar_url": "/user_avatars/2/c4ce28dde2d44a08b2a72cb371fe78d99cffd7c4.png",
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
    
    The URL of the current user's new profile picture.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the request did not include
    exactly one file:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "You must upload exactly one avatar.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the uploaded file exceeds the
    maximum allowed size:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Uploaded file is larger than the allowed limit of 5 MiB",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the uploaded file
    is not a supported image format:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_IMAGE",
      "msg": "Invalid image format",
      "result": "error"
    }
    ```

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
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/avatar'
```

### JavaScript

```javascript
const form = new FormData();
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/avatar', {
  method: 'POST',
  headers: {},
  body: form,
});
console.log(await response.text());
```

### Python

```python
import requests
from contextlib import ExitStack

with ExitStack() as stack:
    files = [
    ]
    response = requests.request('POST', 'https://example.zulipchat.com/api/v1/users/me/avatar', headers={}, files=files)
    print(response.text)
```
