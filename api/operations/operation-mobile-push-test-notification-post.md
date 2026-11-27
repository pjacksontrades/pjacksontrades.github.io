# Send a test notification to mobile device(s)

`POST /mobile_push/test_notification`

Trigger sending a test push notification to the user's
selected mobile device or all of their mobile devices.

**Changes**: Deprecated in Zulip 11.0 (feature level 420).
Clients connecting to newer servers and with E2EE push
notifications support should use the
[Send an E2EE test notification to mobile device(s)](/api/e2ee-test-notify)
endpoint, as this endpoint will be removed in a future release.

Starting with Zulip 8.0 (feature level 234), test
notifications sent via this endpoint use `test` rather than
`test-by-device-token` in the `event` field. Also, as of this
feature level, all mobile push notifications now include a
`realm_name` field.

New in Zulip 8.0 (feature level 217).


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

Request body: application/x-www-form-urlencoded

Type: object

- `token` (optional)
  Type: string
  
  The push token for the device to which to send the test notification.
  
  If this parameter is not submitted, the test notification will be sent
  to all of the user's devices registered on the server.
  
  A mobile client should pass this parameter, to avoid triggering a test
  notification for other clients.
  
  
  Example:
  
  ```json
  "111222"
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
  Reference: [InvalidPushDeviceTokenError](/api/models/invalidpushdevicetokenerror.md); Type: JsonResponseBase & any & any & any

  Reference: [InvalidRemotePushDeviceTokenError](/api/models/invalidremotepushdevicetokenerror.md); Type: JsonResponseBase & any & any & any

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/mobile_push/test_notification' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'token=111222'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/mobile_push/test_notification', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'token=111222',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/mobile_push/test_notification',
    data='token=111222'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
