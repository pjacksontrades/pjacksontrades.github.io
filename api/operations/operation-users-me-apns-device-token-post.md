# Add an APNs device token

`POST /users/me/apns_device_token`

This endpoint adds an APNs device token to register for iOS push notifications.

**Changes**: Deprecated in Zulip 11.0 (feature level 406). Clients connecting
to newer servers and with E2EE push notifications support should use the
[Register E2EE push device](/api/register-push-device) endpoint, as this
endpoint will be removed in a future release.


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

- `appid` (required)
  Type: string
  
  The ID of the Zulip app that is making the request.
  
  **Changes**: In Zulip 8.0 (feature level 223), this parameter was made
  required. Previously, if it was unspecified, the server would use a default
  value (based on the `ZULIP_IOS_APP_ID` server setting, which
  defaulted to `"org.zulip.Zulip"`).
  
  
  Example:
  
  ```json
  "org.zulip.Zulip"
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
    
    A typical failed JSON response for when the APNs token is invalid:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Invalid APNS token",
      "code": "BAD_REQUEST"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/apns_device_token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'token=c0ffee&appid=org.zulip.Zulip'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/apns_device_token', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'token=c0ffee&appid=org.zulip.Zulip',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/users/me/apns_device_token',
    data='token=c0ffee&appid=org.zulip.Zulip'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
