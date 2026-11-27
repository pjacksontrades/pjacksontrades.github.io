# Regenerate your API key

`POST /users/me/api_key/regenerate`

!!! warn ""

     **Note**: Users should treat their Zulip API key as
     [carefully as they would their password](/help/protect-your-account).

Generate a new API key for the user making the request.

Changing a user's API key will immediately log them out of Zulip
on devices registered for [mobile push notifications][mobile-push].

**Changes**: Before Zulip 12.0 (feature level 492),
regenerating a user's API key didn't remove all of the user's
[E2EE push device registrations](/api/register-push-device),
so E2EE push notifications could still be sent.

[mobile-push]: https://zulip.readthedocs.io/en/latest/production/mobile-push-notifications.html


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
    "api_key": "a1b2c3d4e5f6g7h8i9j0"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `api_key` (required)
    Type: string
    
    The new API key for the user.
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/api_key/regenerate'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/api_key/regenerate', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/users/me/api_key/regenerate')
print(response.text)
```
