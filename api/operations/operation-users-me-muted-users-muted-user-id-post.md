# Mute a user

`POST /users/me/muted_users/{muted_user_id}`

[Mute a user](/help/mute-a-user) from the perspective of the requesting
user. Messages sent by muted users will be automatically marked as read
and hidden for the user who muted them.

Muted users should be implemented by clients as follows:

- The server will immediately mark all messages sent by the muted
  user as read. This will automatically clear any existing mobile
  push notifications related to the muted user.
- The server will mark any new messages sent by the muted user as read
  for the requesting user's account, which prevents all email and mobile
  push notifications.
- Clients should exclude muted users from presence lists or other UI
  for viewing or composing one-on-one direct messages. One-on-one direct
  messages sent by muted users should be hidden everywhere in the Zulip UI.
- Channel messages and group direct messages sent by the muted
  user should avoid displaying the content and name/avatar,
  but should display that N messages by a muted user were
  hidden (so that it is possible to interpret the messages by
  other users who are talking with the muted user).
- Group direct message conversations including the muted user
  should display muted users as "Muted user", rather than
  showing their name, in lists of such conversations, along with using
  a blank grey avatar where avatars are displayed.
- Administrative/settings UI elements for showing "All users that exist
  on this channel or realm", e.g. for organization
  administration or showing channel subscribers, should display
  the user's name as normal.

**Changes**: New in Zulip 4.0 (feature level 48).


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

- `muted_user_id` (path, integer, required) - The ID of the user to mute/unmute.

**Changes**: Before Zulip 8.0 (feature level 188), bot users could not
be muted/unmuted, and specifying a bot user's ID returned an error response.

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
    
    An example JSON response for when the user ID is the current
    user's ID:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Cannot mute self",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the user is nonexistent or inaccessible:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "No such user",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the user is already muted:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "User already muted",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/muted_users/10'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/muted_users/10', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/users/me/muted_users/10')
print(response.text)
```
