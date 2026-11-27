# Get a user's status

`GET /users/{user_id}/status`

Get the [status](/help/status-and-availability) currently set by a
user in the organization.

**Changes**: New in Zulip 9.0 (feature level 262). Previously,
user statuses could only be fetched via the [`POST
/register`](/api/register-queue) endpoint.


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

- `user_id` (path, integer, required) - The target user's ID.

  Type: integer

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
    "status": {
      "status_text": "on vacation",
      "emoji_name": "car",
      "emoji_code": "1f697",
      "reaction_type": "unicode_emoji"
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `status` (optional)
    Type: any & UserStatus
    
    allOf:
      Type: any
      
      The status set by the user. Note that, if the user doesn't have a status
      currently set, then the returned dictionary will be empty as none of the
      keys listed below will be present.
      
    
      Reference: [UserStatus](/api/models/userstatus.md); Type: UserStatus
  
  Additional properties: false

- 400: Success.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON error response when the user does not exist:
  
  
  Example:
  
  ```json
  {
    "result": "error",
    "msg": "No such user",
    "code": "BAD_REQUEST"
  }
  ```

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/12/status'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/12/status', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/12/status')
print(response.text)
```
