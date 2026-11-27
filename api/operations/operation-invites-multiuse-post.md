# Create a reusable invitation link

`POST /invites/multiuse`

Create a [reusable invitation link](/help/invite-new-users#create-a-reusable-invitation-link)
which can be used to invite new users to the organization.

**Changes**: In Zulip 8.0 (feature level 209), added support for non-admin
users [with permission](/help/restrict-account-creation#change-who-can-send-invitations)
to use this endpoint. Previously, it was restricted to administrators only.

In Zulip 6.0 (feature level 126), the `invite_expires_in_days`
parameter was removed and replaced by `invite_expires_in_minutes`.

In Zulip 5.0 (feature level 117), added support for passing `null` as
the `invite_expires_in_days` parameter to request an invitation that never
expires.

In Zulip 5.0 (feature level 96), the `invite_expires_in_days` parameter was
added which specified the number of days before the invitation would expire.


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

- `invite_expires_in_minutes` (optional)
  Reference: [InviteExpirationParameter](/api/models/inviteexpirationparameter.md); Type: InviteExpirationParameter; nullable
  
  The number of minutes before the invitation will expire. If `null`, the
  invitation will never expire. If unspecified, the server will use a default
  value (based on the `INVITATION_LINK_VALIDITY_MINUTES` server setting, which
  defaults to 14400, i.e. 10 days) for when the invitation will expire.
  
  **Changes**: New in Zulip 6.0 (feature level 126). Previously, there was an
  `invite_expires_in_days` parameter, which specified the duration in days instead
  of minutes.
  
  
  Example:
  
  ```json
  14400
  ```

- `invite_as` (optional)
  Reference: [InviteRoleParameter](/api/models/inviteroleparameter.md); Type: InviteRoleParameter
  
  The [organization-level role](/api/roles-and-permissions) of the user that is
  created when the invitation is accepted.
  Possible values are:
  
  - 100 = Organization owner
  - 200 = Organization administrator
  - 300 = Organization moderator
  - 400 = Member
  - 600 = Guest
  
  Users can only create invitation links for
  [roles with equal or stricter restrictions](/api/roles-and-permissions#permission-levels)
  as their own. For example, a moderator cannot invite someone to be an owner
  or administrator, but they can invite them to be a moderator or member.
  
  **Changes**: In Zulip 4.0 (feature level 61), added support for inviting
  users as moderators.
  
  
  default: 400
  
  enum: [100,200,300,400,600]
  
  Example:
  
  ```json
  600
  ```

- `stream_ids` (optional)
  Type: Array<integer>
  
  A list containing the [IDs of the channels](/api/get-stream-id) that the
  newly created user will be automatically subscribed to if the invitation
  is accepted, in addition to any default channels that the new user may
  be subscribed to based on the `include_realm_default_subscriptions`
  parameter.
  
  Requested channels must either be default channels for the
  organization, or ones the acting user has permission to add
  subscribers to.
  
  This list must be empty if the current user has the unlikely
  configuration of being able to create reusable invitation links while
  lacking permission to [subscribe other users to
  channels][can-subscribe-others].
  
  **Changes**: Prior to Zulip 10.0 (feature level 342), default channels
  that the acting user did not directly have permission to add
  subscribers to would be rejected.
  
  [can-subscribe-others]: /help/configure-who-can-invite-to-channels
  
  
  default: []
  
  Example:
  
  ```json
  [
    1,
    10
  ]
  ```
  
  Items:
    Type: integer

- `group_ids` (optional)
  Type: Array<integer>
  
  A list containing the [IDs of the user groups](/api/get-user-groups) that
  the newly created user will be automatically added to if the invitation
  is accepted. If the list is empty, then the new user will not be
  added to any user groups. The acting user must have permission to add users
  to the groups listed in this request.
  
  **Changes**: New in Zulip 10.0 (feature level 322).
  
  
  default: []
  
  Example:
  
  ```json
  []
  ```
  
  Items:
    Type: integer

- `include_realm_default_subscriptions` (optional)
  Type: boolean
  
  Boolean indicating whether the newly created user should be subscribed
  to the [default channels][default-channels] for the organization.
  
  Note that this parameter can be `true` even if the current user does
  not generally have permission to [subscribe other users to
  channels][can-subscribe-others].
  
  **Changes**: New in Zulip 9.0 (feature level 261). Previous versions
  of Zulip behaved as though this parameter was always `false`; clients
  needed to include the organization's default channels in the
  `stream_ids` parameter for a newly created user to be automatically
  subscribed to them.
  
  [default-channels]: /help/set-default-channels-for-new-users
  [can-subscribe-others]: /help/configure-who-can-invite-to-channels
  
  
  default: false
  
  Example:
  
  ```json
  false
  ```

- `welcome_message_custom_text` (optional)
  Type: string; nullable
  
  Custom message text, in Zulip Markdown format, to be sent by the
  Welcome Bot to new users that join the organization via this
  invitation.
  
  Maximum length is 8000 Unicode code points.
  
  Only organization administrators can use this feature; for other
  users, the value is always `null`.
  
  - `null`: the organization's default `welcome_message_custom_text` is used.
  - Empty string: no Welcome Bot custom message is sent.
  - Otherwise, the provided string is the custom message.
  
  **Changes**: New in Zulip 11.0 (feature level 416).
  
  
  Example:
  
  ```json
  "Welcome to Zulip! We're excited to have you on board."
  ```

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
    "invite_link": "https://example.zulipchat.com/join/yddhtzk4jgl7rsmazc5fyyyy/"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `invite_link` (optional)
    Type: string
    
    The URL of the [reusable invitation link](/help/invite-new-users#create-a-reusable-invitation-link)
    that was created by this request.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response for when the user doesn't have permission
    to send invitations.
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Insufficient permission",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response for when any of the specified channels
    does not exist or the user does not have permission to access one of
    the targeted channels.
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Invalid channel ID 11. No invites were sent.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response for when the user doesn't have permission
    to subscribe other users to channels and `stream_ids` is not empty.
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "You do not have permission to subscribe other users to channels.",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/invites/multiuse' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'invite_expires_in_minutes=14400&invite_as=600&stream_ids=1&stream_ids=10&include_realm_default_subscriptions=false&welcome_message_custom_text=Welcome%20to%20Zulip%21%20We%27re%20excited%20to%20have%20you%20on%20board.'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/invites/multiuse', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'invite_expires_in_minutes=14400&invite_as=600&stream_ids=1&stream_ids=10&include_realm_default_subscriptions=false&welcome_message_custom_text=Welcome%20to%20Zulip%21%20We%27re%20excited%20to%20have%20you%20on%20board.',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/invites/multiuse',
    data='invite_expires_in_minutes=14400&invite_as=600&stream_ids=1&stream_ids=10&include_realm_default_subscriptions=false&welcome_message_custom_text=Welcome%20to%20Zulip%21%20We%27re%20excited%20to%20have%20you%20on%20board.'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
