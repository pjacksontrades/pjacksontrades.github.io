# Remove an APNs device token

`DELETE /users/me/apns_device_token`

This endpoint removes an APNs device token for iOS push notifications.

**Changes**: Deprecated in Zulip 11.0 (feature level 406) and will be
removed in a future release. Clients connecting to newer servers and
with E2EE push notifications support should delete the account record
in their local accounts table that corresponds to the `push_account_id`
supplied when registering via the [Register E2EE push device](/api/register-push-device)
endpoint, to stop displaying notifications for that registration.


Deprecated.

Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Request body: application/x-www-form-urlencoded (required)

Type: object

- `token` (required)
  Type: string
  
  The token provided by the device.
  
  
  Example:
  
  ```json
  "c0ffee"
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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when the token's length is invalid
    or it is empty:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Empty or invalid length token",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when the token does not exist:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Token does not exist",
      "code": "BAD_REQUEST"
    }
    ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/users/me/apns_device_token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'token=c0ffee'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/apns_device_token', {
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'token=c0ffee',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete(
    'https://example.zulipchat.com/api/v1/users/me/apns_device_token',
    data='token=c0ffee'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
