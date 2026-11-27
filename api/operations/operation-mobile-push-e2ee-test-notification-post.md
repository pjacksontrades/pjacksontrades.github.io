# Send an E2EE test notification to mobile device(s)

`POST /mobile_push/e2ee/test_notification`

Trigger sending an end-to-end encrypted (E2EE) test push notification
to the user's selected mobile device or all of their mobile devices.

**Changes**: New in Zulip 11.0 (feature level 420).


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

- `device_id` (optional)
  Type: integer
  
  The ID for the device to which to send the test notification.
  
  If this parameter is not submitted, the E2EE test notification will
  be sent to all of the user's devices registered on the server.
  
  A mobile client should pass this parameter, to avoid triggering a test
  notification for other clients.
  
  See [`POST /register_client_device`](/api/register-client-device)
  for details on device ID.
  
  **Changes**: New in Zulip 12.0 (feature level 468).
  
  Previously, `push_account_id` was used.
  
  
  Example:
  
  ```json
  1144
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
  Reference: [NoActivePushDeviceError](/api/models/noactivepushdeviceerror.md); Type: JsonResponseBase & any & any & any

- 403: Forbidden.


Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Reference: [PushNotificationAdminActionRequiredError](/api/models/pushnotificationadminactionrequirederror.md); Type: JsonResponseBase & any & any & any

- 502: Bad gateway.


Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Reference: [FailedToConnectBouncerError](/api/models/failedtoconnectbouncererror.md); Type: JsonResponseBase & any & any & any

  Reference: [InternalBouncerServerError](/api/models/internalbouncerservererror.md); Type: JsonResponseBase & any & any & any

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/mobile_push/e2ee/test_notification' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'device_id=1144'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/mobile_push/e2ee/test_notification', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'device_id=1144',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/mobile_push/e2ee/test_notification',
    data='device_id=1144'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
