# Unsubscribe from a channel

`DELETE /users/me/subscriptions`

Unsubscribe yourself or other users from one or more channels.

In addition to managing the current user's subscriptions, this
endpoint can be used to remove other users from channels. This
is possible in 3 situations:

- Organization administrators can remove any user from any
  channel.
- Users can remove a bot that they own from any channel that
  the user [can access](/help/channel-permissions).
- Users can unsubscribe any user from a channel if they [have
  access](/help/channel-permissions) to the channel and are a
  member of the [user group](/api/get-user-groups) specified
  by the [`can_remove_subscribers_group`][can-remove-parameter]
  for the channel.

When other users are removed from a channel, they may receive
a direct message notifying them that they were unsubscribed by
the current user; see
[`send_messages_to_removed_subscribers`][send-notifications-param]
below.

**Changes**: Prior to Zulip 13.0 (feature level 515), the
server never sent direct messages to users who were unsubscribed
from one or more channels by the current user.

Before Zulip 10.0 (feature level 362), subscriptions in archived
channels could not be modified.

Before Zulip 8.0 (feature level 208), if a user specified by
the [`principals`][principals-param] parameter was a
deactivated user, or did not exist, then an HTTP status code
of 403 was returned with `code: "UNAUTHORIZED_PRINCIPAL"` in
the error response. As of this feature level, an HTTP status
code of 400 is returned with `code: "BAD_REQUEST"` in the
error response for these cases.

Before Zulip 8.0 (feature level 197),
the `can_remove_subscribers_group` setting
was named `can_remove_subscribers_group_id`.

Before Zulip 7.0 (feature level 161), the
`can_remove_subscribers_group_id` for all channels was always
the system group for organization administrators.

Before Zulip 6.0 (feature level 145), users had no special
privileges for managing bots that they own.

[principals-param]: /api/unsubscribe#parameter-principals
[can-remove-parameter]: /api/subscribe#parameter-can_remove_subscribers_group
[send-notifications-param]: /api/unsubscribe#parameter-send_messages_to_removed_subscribers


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

- `subscriptions` (required)
  Type: Array<string>
  
  A list of channel names to unsubscribe from. This parameter is called
  `streams` in our Python API.
  
  
  Example:
  
  ```json
  [
    "Verona",
    "Denmark"
  ]
  ```
  
  Items:
    Type: string

- `principals` (optional)
  Reference: [Principals](/api/models/principals.md); Type: Array<string> | Array<integer>
  
  A list of user IDs (preferred) or Zulip API email
  addresses of the users to be subscribed to or unsubscribed
  from the channels specified in the `subscriptions` parameter.
  
  If not provided, then the requesting user/bot will be
  subscribed/unsubscribed from the specified channels.
  
  **Changes**: Before Zulip 3.0 (feature level 9), only the
  Zulip API email address string format was supported.
  
  
  Example:
  
  ```json
  [
    11
  ]
  ```

- `send_messages_to_removed_subscribers` (optional)
  Type: boolean
  
  Whether other users unsubscribed via this request should be sent a
  direct message, from Notification Bot, notifying them that they
  were unsubscribed and by whom.
  
  The server will never send direct messages when the total number of
  users who were unsubscribed from channels in this request was more
  than the value of `max_bulk_subscription_messages`, which is
  available in the [`POST /register`](/api/register-queue) response.
  
  **Changes**: New in Zulip 13.0 (feature level 515).
  
  
  default: true
  
  Example:
  
  ```json
  true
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
    "messages_sent_to_removed_subscribers": true,
    "msg": "",
    "not_removed": [],
    "removed": [
      "testing-help"
    ],
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `not_removed` (optional)
    Type: Array<string>
    
    A list of the names of channels that the user is already unsubscribed
    from, and hence doesn't need to be unsubscribed.
    
    
    Items:
      Type: string
  
  - `removed` (optional)
    Type: Array<string>
    
    A list of the names of channels which were unsubscribed from as a result
    of the query.
    
    
    Items:
      Type: string
  
  - `messages_sent_to_removed_subscribers` (optional)
    Type: boolean
    
    Only present if the parameter `send_messages_to_removed_subscribers`
    in the request was `true`.
    
    Whether Notification Bot DMs were in fact sent to the removed
    subscribers as requested by the
    `send_messages_to_removed_subscribers` parameter. Clients may
    find this value useful to communicate with users about the
    effect of this request.
    
    **Changes**: New in Zulip 13.0 (feature level 515).
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [NonExistingChannelNameError](/api/models/nonexistingchannelnameerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for when the target channel does not exist:
  

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/users/me/subscriptions' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'subscriptions=Verona&subscriptions=Denmark&principals=11&send_messages_to_removed_subscribers=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/subscriptions', {
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'subscriptions=Verona&subscriptions=Denmark&principals=11&send_messages_to_removed_subscribers=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete(
    'https://example.zulipchat.com/api/v1/users/me/subscriptions',
    data='subscriptions=Verona&subscriptions=Denmark&principals=11&send_messages_to_removed_subscribers=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
