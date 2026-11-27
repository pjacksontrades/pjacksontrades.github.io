# Deactivate a user

`DELETE /users/{user_id}`

[Deactivates a
user](https://zulip.com/help/deactivate-or-reactivate-a-user)
given their user ID.

Note that any bots controlled by the user will be deactivated
before the user; clients that don't want this behavior are
expected to prompt the user to adjust the bot's owners before
making this API request.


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

- `actions` (query, unknown, optional) - Additional actions for the server to perform while deactivating the user.

As with the actual deactivation, actions are first applied
to any bots controlled by the target user, and then to the
target user.

**Changes**: New in Zulip 12.0 (feature level 459).


Request body: application/x-www-form-urlencoded

Type: object

- `deactivation_notification_comment` (optional)
  Type: string
  
  If not `null`, requests that the deactivated user receive
  a notification email about their account deactivation.
  
  If not `""`, encodes custom text written by the administrator
  to be included in the notification email.
  
  **Changes**: New in Zulip 5.0 (feature level 135).
  
  
  Example:
  
  ```json
  "Farewell!\n"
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

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON error response when attempting to deactivate the only
  organization owner in an organization:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Cannot deactivate the only organization owner",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/users/12?actions=%7B%22delete_profile%22%3Afalse%2C%22delete_public_channel_messages%22%3Afalse%2C%22delete_private_channel_messages%22%3Afalse%2C%22delete_direct_messages%22%3Afalse%7D' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'deactivation_notification_comment=Farewell%21%0A'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/12?actions=%7B%22delete_profile%22%3Afalse%2C%22delete_public_channel_messages%22%3Afalse%2C%22delete_private_channel_messages%22%3Afalse%2C%22delete_direct_messages%22%3Afalse%7D', {
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'deactivation_notification_comment=Farewell%21%0A',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete(
    'https://example.zulipchat.com/api/v1/users/12?actions=%7B%22delete_profile%22%3Afalse%2C%22delete_public_channel_messages%22%3Afalse%2C%22delete_private_channel_messages%22%3Afalse%2C%22delete_direct_messages%22%3Afalse%7D',
    data='deactivation_notification_comment=Farewell%21%0A'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
