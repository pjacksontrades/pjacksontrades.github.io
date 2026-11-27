# Resend an email invitation

`POST /invites/{invite_id}/resend`

Resend an [email invitation](/help/invite-new-users#send-email-invitations).

A user can only resend [invitations that they can
manage](/help/invite-new-users#manage-pending-invitations).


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

- `invite_id` (path, integer, required) - The ID of the email invitation to be resent.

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
    
    A typical failed JSON response for an invalid email invitation ID:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "No such invitation",
      "code": "BAD_REQUEST"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/invites/1/resend'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/invites/1/resend', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/invites/1/resend')
print(response.text)
```
