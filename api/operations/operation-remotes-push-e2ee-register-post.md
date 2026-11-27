# Register E2EE push device to bouncer

`POST /remotes/push/e2ee/register`

Register a push device to bouncer to receive end-to-end encrypted
mobile push notifications.

Self-hosted servers use this endpoint to asynchronously register
a push device to the bouncer server after receiving a request from
the mobile client to [register E2EE push device](/api/register-push-device).

It is not meant to be used by mobile clients directly.

**Changes**: New in Zulip 11.0 (feature level 406).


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

- `realm_uuid` (required)
  Type: string
  
  The UUID of the realm to which the push device
  being registered belongs.
  
  
  Example:
  
  ```json
  "9aa61d0b-8ce5-488d-8e9e-fedc346e6836"
  ```

- `token_id` (required)
  Type: string
  
  The `token_id` value provided by the mobile client
  to [register E2EE push device](/api/register-push-device).
  
  **Changes**: New in Zulip 12.0 (feature level 468),
  replacing `push_account_id`.
  
  
  Example:
  
  ```json
  "+wKIhyAx/Eg="
  ```

- `encrypted_push_registration` (required)
  Type: string
  
  The `encrypted_push_registration` value provided by the mobile client
  to [register E2EE push device](/api/register-push-device).
  
  
  Example:
  
  ```json
  "encrypted-push-registration-data"
  ```

- `bouncer_public_key` (required)
  Type: string
  
  The `bouncer_public_key` value provided by the mobile client
  to [register E2EE push device](/api/register-push-device).
  
  
  Example:
  
  ```json
  "bouncer-public-key"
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
    
    An example JSON response for when the given `bouncer_public_key` is invalid:
    
    
    Example:
    
    ```json
    {
      "code": "INVALID_BOUNCER_PUBLIC_KEY",
      "msg": "Invalid bouncer_public_key",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the given `encrypted_push_registration` is stale:
    
    
    Example:
    
    ```json
    {
      "code": "REQUEST_EXPIRED",
      "msg": "Request expired",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when either the bouncer fails to decrypt
    the given `encrypted_push_registration` or the decrypted data is invalid:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Invalid encrypted_push_registration",
      "result": "error"
    }
    ```

- 403: Forbidden.


Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when no realm is registered for
  the authenticated server on the bouncer for the given `realm_uuid`:
  
  
  Example:
  
  ```json
  {
    "code": "MISSING_REMOTE_REALM",
    "msg": "Organization not registered",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/remotes/push/e2ee/register' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'realm_uuid=9aa61d0b-8ce5-488d-8e9e-fedc346e6836&token_id=%2BwKIhyAx%2FEg%3D&encrypted_push_registration=encrypted-push-registration-data&bouncer_public_key=bouncer-public-key'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/remotes/push/e2ee/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'realm_uuid=9aa61d0b-8ce5-488d-8e9e-fedc346e6836&token_id=%2BwKIhyAx%2FEg%3D&encrypted_push_registration=encrypted-push-registration-data&bouncer_public_key=bouncer-public-key',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/remotes/push/e2ee/register',
    data='realm_uuid=9aa61d0b-8ce5-488d-8e9e-fedc346e6836&token_id=%2BwKIhyAx%2FEg%3D&encrypted_push_registration=encrypted-push-registration-data&bouncer_public_key=bouncer-public-key'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
