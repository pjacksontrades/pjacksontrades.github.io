# Get own user

`GET /users/me`

Get basic data about the user/bot that requests this endpoint.

**Changes**: Removed `is_billing_admin` field in Zulip 10.0 (feature level 363), as it was
replaced by the `can_manage_billing_group` realm setting.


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

- 200: Success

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
    "avatar_url": "https://secure.gravatar.com/avatar/af4f06322c177ef4e1e9b2c424986b54?d=identicon&version=1",
    "avatar_version": 1,
    "email": "iago@zulip.com",
    "delivery_email": "iago@zulip.com",
    "full_name": "Iago",
    "is_admin": true,
    "is_owner": false,
    "role": 200,
    "is_guest": false,
    "is_bot": false,
    "is_active": true,
    "timezone": "",
    "date_joined": "2019-10-20T07:50:53.728864+00:00",
    "max_message_id": 30,
    "msg": "",
    "result": "success",
    "user_id": 5,
    "is_imported_stub": false,
    "profile_data": {
      "1": {
        "value": "+1-234-567-8901",
        "rendered_value": "<p>+1-234-567-8901</p>"
      },
      "2": {
        "rendered_value": "<p>Betrayer of Othello.</p>",
        "value": "Betrayer of Othello."
      },
      "3": {
        "value": "Apples",
        "rendered_value": "<p>Apples</p>"
      },
      "4": {
        "value": "emacs"
      },
      "5": {
        "value": "2000-01-01"
      },
      "6": {
        "value": "https://zulip.readthedocs.io/en/latest/"
      },
      "7": {
        "value": "[10]"
      },
      "8": {
        "value": "zulip"
      }
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `avatar_url` (optional)
    Type: string
    
    URL for the requesting user's avatar.
    
    **Changes**: New in Zulip 2.1.0.
    
    
    Example:
    
    ```json
    "x"
    ```
  
  - `avatar_version` (optional)
    Type: integer
    
    Version for the requesting user's avatar. Used for cache-busting requests
    for the user's avatar. Clients generally shouldn't need to use this;
    most avatar URLs sent by Zulip will already end with `?v={avatar_version}`.
    
    **Changes**: New in Zulip 3.0 (feature level 10).
    
    
    Example:
    
    ```json
    1
    ```
  
  - `email` (optional)
    Type: string
    
    Zulip API email of the requesting user.
    
    
    Example:
    
    ```json
    "iago@zulip.com"
    ```
  
  - `full_name` (optional)
    Type: string
    
    Full name of the requesting user.
    
    
    Example:
    
    ```json
    "Iago"
    ```
  
  - `is_admin` (optional)
    Type: boolean
    
    A boolean indicating if the requesting user is an admin.
    
    
    Example:
    
    ```json
    true
    ```
  
  - `is_owner` (optional)
    Type: boolean
    
    A boolean indicating if the requesting user is
    an organization owner.
    
    **Changes**: New in Zulip 3.0 (feature level 8).
    
    
    Example:
    
    ```json
    false
    ```
  
  - `role` (optional)
    Type: integer
    
    [Organization-level role](/api/roles-and-permissions) of
    the requesting user.
    Possible values are:
    
    - 100 = Organization owner
    - 200 = Organization administrator
    - 300 = Organization moderator
    - 400 = Member
    - 600 = Guest
    
    **Changes**: New in Zulip 4.0 (feature level 59).
    
    
    enum: [100,200,300,400,600]
  
  - `is_guest` (optional)
    Type: boolean
    
    A boolean indicating if the requesting user is a guest.
    
    **Changes**: New in Zulip 3.0 (feature level 10).
    
    
    Example:
    
    ```json
    false
    ```
  
  - `is_bot` (optional)
    Type: boolean
    
    A boolean indicating if the requesting user is a bot.
    
    
    Example:
    
    ```json
    false
    ```
  
  - `is_active` (optional)
    Type: boolean
    
    A boolean specifying whether the requesting user account
    has been deactivated.
    
    **Changes**: New in Zulip 3.0 (feature level 10).
    
    
    Example:
    
    ```json
    true
    ```
  
  - `timezone` (optional)
    Type: string
    
    The IANA identifier of the requesting user's [profile time zone](/help/change-your-timezone),
    which is used primarily to display the user's local time to other users.
    
    **Changes**: New in Zulip 3.0 (feature level 10).
    
    
    Example:
    
    ```json
    ""
    ```
  
  - `date_joined` (optional)
    Type: string
    
    The time when the user joined. For users imported from other
    applications and users created via the API, this is set to the
    account creation time until the user logs in for the first time,
    after which it is updated to that login time.
    
    For imported users, clients can use the `is_imported_stub` flag
    to determine how to display this field: when `is_imported_stub`
    is `true`, the user has not yet logged in and this value is the
    account creation time during import; when `is_imported_stub` is
    `false`, this value reflects when the user first logged in.
    
    **Changes**: Starting with Zulip 12.0 (feature level 475),
    this field is updated when an imported stub user or a user created
    via the API logs in for the first time.
    
    New in Zulip 3.0 (feature level 10).
    
    
    Example:
    
    ```json
    "2019-10-20T07:50:53.728864+00:00"
    ```
  
  - `max_message_id` (optional)
    Type: integer
    
    The integer ID of the last message received by the requesting
    user's account.
    
    **Deprecated**. We plan to remove this in favor of recommending
    using `GET /messages` with `"anchor": "newest"`.
    
    
    deprecated: true
    
    Example:
    
    ```json
    30
    ```
  
  - `user_id` (optional)
    Type: integer
    
    The user's ID.
    
    
    Example:
    
    ```json
    1
    ```
  
  - `delivery_email` (optional)
    Type: string
    
    The requesting user's real email address.
    
    **Changes**: Prior to Zulip 7.0 (feature level 163), this field was
    present only when `email_address_visibility` was restricted and the
    requesting user had permission to access realm users' emails. As of
    this feature level, this field is always present.
    
  
  - `is_imported_stub` (optional)
    Type: boolean
    
    Indicates whether this user object is a stub account imported from
    another chat system. Stub accounts are used to represent the senders
    for imported messages. Stub accounts can be converted to regular Zulip
    accounts when the user starts using Zulip, preserving that imported
    user's message history.
    
    **Changes**: New in Zulip 12.0 (feature level 433).
    
    
    Example:
    
    ```json
    false
    ```
  
  - `profile_data` (optional)
    Reference: [ProfileData](/api/models/profiledata.md); Type: ProfileData
    
    Only present if `is_bot` is false; bots can't have custom profile fields.
    
    A dictionary containing custom profile field data for the user. Each entry
    maps the integer ID of a custom profile field in the organization to a
    dictionary containing the user's data for that field. Generally the data
    includes just a single `value` key; for those custom profile fields
    supporting Markdown, a `rendered_value` key will also be present.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/me'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/me')
print(response.text)
```
