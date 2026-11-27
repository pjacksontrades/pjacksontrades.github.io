# Update your presence

`POST /users/me/presence`

Update the current user's [presence][availability] and fetch presence data
of other users in the organization.

This endpoint is meant to be used by clients for both:

- Reporting the current user's presence status (`"active"` or `"idle"`)
  to the server.

- Obtaining the presence data of all other users in the organization via
  regular polling.

Accurate user presence is one of the most expensive parts of any
chat application (in terms of bandwidth and other resources). Therefore,
it is important that clients implementing Zulip's user presence system
use the modern [`last_update_id`](#parameter-last_update_id) protocol to
minimize fetching duplicate user presence data.

Client apps implementing presence are recommended to also consume [`presence`
events](/api/get-events#presence)), in order to learn about newly online users
immediately.

The Zulip server is responsible for implementing [invisible mode][invisible],
which disables sharing a user's presence data. Nonetheless, clients
should check the `presence_enabled` field in user objects in order to
display the current user as online or offline based on whether they are
sharing their presence information.

**Changes**: As of Zulip 8.0 (feature level 228), if the
`CAN_ACCESS_ALL_USERS_GROUP_LIMITS_PRESENCE` server-level setting is
`true`, then user presence data in the response is [limited to users
the current user can see/access][limit-visibility].

[limit-visibility]: /help/guest-users#configure-whether-guests-can-see-all-other-users
[invisible]: /help/status-and-availability#invisible-mode
[availability]: /help/status-and-availability#availability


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

- `last_update_id` (optional)
  Type: integer
  
  The identifier that specifies what presence data the client already
  has received, which allows the server to only return more recent
  user presence data.
  
  This should be set to `-1` during initialization of the client in
  order to fetch all user presence data, unless the client is obtaining
  initial user presence metadata from the
  [`POST /register`](/api/register-queue) endpoint.
  
  In subsequent queries to this endpoint, this value should be set to the
  most recent value of `presence_last_update_id` returned by the server
  in this endpoint's response, which implements incremental fetching
  of user presence data.
  
  When this parameter is passed, the user presence data in the response
  will always be in the modern format.
  
  **Changes**: New in Zulip 9.0 (feature level 263). Previously, the
  server sent user presence data for all users who had been active in the
  last two weeks unconditionally.
  
  
  Example:
  
  ```json
  5
  ```

- `history_limit_days` (optional)
  Type: integer
  
  Limits how far back in time to fetch user presence data. If not specified,
  defaults to 14 days. A value of N means that the oldest presence data
  fetched will be from at most N days ago.
  
  Note that this is only useful during the initial user presence data fetch,
  as subsequent fetches should use the `last_update_id` parameter, which
  will act as the limit on how much presence data is returned. `history_limit_days`
  is ignored if `last_update_id` is passed with a value greater than `0`,
  indicating that the client already has some presence data.
  
  **Changes**: New in Zulip 10.0 (feature level 288).
  
  
  Example:
  
  ```json
  365
  ```

- `new_user_input` (optional)
  Type: boolean
  
  Whether the user has interacted with the client (e.g. moved the mouse,
  used the keyboard, etc.) since the previous presence request from this
  client.
  
  The server uses data from this parameter to implement certain [usage
  statistics](/help/analytics).
  
  User interface clients that might run in the background, without the
  user ever interacting with them, should be careful to only pass `true`
  if the user has actually interacted with the client in order to avoid
  corrupting usage statistics graphs.
  
  
  default: false
  
  Example:
  
  ```json
  false
  ```

- `ping_only` (optional)
  Type: boolean
  
  Whether the client is sending a ping-only request, meaning it only
  wants to update the user's presence `status` on the server.
  
  Otherwise, also requests the server return user presence data for all
  users in the organization, which is further specified by the
  [`last_update_id`](#parameter-last_update_id) parameter.
  
  
  default: false
  
  Example:
  
  ```json
  false
  ```

- `slim_presence` (optional)
  Type: boolean
  
  Legacy parameter for configuring the format (modern or legacy) in
  which the server will return user presence data for the organization.
  
  Modern clients should use
  [`last_update_id`](#parameter-last_update_id), which guarantees that
  user presence data will be returned in the modern format, and
  should not pass this parameter as `true` unless interacting with an
  older server.
  
  Legacy clients that do not yet support `last_update_id` may use the
  value of `true` to request the modern format for user presence data.
  
  **Note**: The legacy format for user presence data will be removed
  entirely in a future release.
  
  **Changes**: **Deprecated** in Zulip 9.0 (feature level 263). Using
  the modern `last_update_id` parameter is the recommended way to
  request the modern format for user presence data.
  
  New in Zulip 3.0 (no feature level as it was an unstable API at that
  point).
  
  
  default: false
  
  deprecated: true
  
  Example:
  
  ```json
  false
  ```

- `status` (required)
  Type: string
  
  The status of the user on this client.
  
  Clients should report the user as `"active"` on this device if the client
  knows that the user is presently using the device (and thus would
  potentially see a notification immediately), even if the user
  has not directly interacted with the Zulip client.
  
  Otherwise, it should report the user as `"idle"`.
  
  See the related [`new_user_input`](#parameter-new_user_input) parameter
  for how a client should report whether the user is actively using the
  Zulip client.
  
  
  enum: ["idle","active"]
  
  Example:
  
  ```json
  "active"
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
  
  - `result` (required)
    Type: any
  
  - `msg` (required)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `presence_last_update_id` (optional)
    Type: integer
    
    The identifier for the latest user presence data returned in
    the `presences` data of the response.
    
    If a value was passed for `last_update_id`, then this is
    guaranteed to be equal to or greater than that value. If it
    is the same value, then that indicates to the client that
    there were no updates to previously received user presence
    data.
    
    The client should then pass this value as the `last_update_id`
    parameter when it next queries this endpoint, in order to only
    receive new user presence data and avoid redundantly fetching
    already known information.
    
    This will be `-1` if no value was passed for
    [`last_update_id`](#parameter-last_update_id) and no user
    presence data was returned by the server. This can happen, for
    example, if an organization has disabled presence.
    
    **Changes**: New in Zulip 9.0 (feature level 263).
    
  
  - `server_timestamp` (optional)
    Type: number
    
    Only present if `ping_only` is `false`.
    
    The time when the server fetched the `presences` data included
    in the response.
    
  
  - `presences` (optional)
    Type: object
    
    Only present if `ping_only` is `false`.
    
    A dictionary where each entry describes the presence details
    of a user in the Zulip organization. Entries can be in either
    the modern presence format or the legacy presence format.
    
    These entries will be the modern presence format when the
    `last_updated_id` parameter is passed, or when the deprecated
    `slim_presence` parameter is `true`.
    
    If the deprecated `slim_presence` parameter is `false` and the
    `last_updated_id` parameter is omitted, the entries will be in
    the legacy presence API format.
    
    **Note**: The legacy presence format should only be used when
    interacting with old servers. It will be removed as soon as
    doing so is practical.
    
    
    Additional properties: 
      Type: ModernPresenceFormat | object
      
      Will be one of these two formats (modern or legacy) for user
      presence data:
      
      
      oneOf:
        Reference: [ModernPresenceFormat](/api/models/modernpresenceformat.md); Type: ModernPresenceFormat
        
        `{user_id}`: Presence data (modern format) for the user with
        the specified ID.
        
      
        Type: object
        
        `{user_email}`: Presence data (legacy format) for the user with
        the specified Zulip API email.
        
        
        Additional properties: 
          Reference: [LegacyPresenceFormat](/api/models/legacypresenceformat.md); Type: LegacyPresenceFormat
          
          `{client_name}` or `"aggregated"`: Object containing the details of the user's
          presence.
          
          **Changes**: Starting with Zulip 7.0 (feature level 178), this will always
          contain two keys, `"website"` and `"aggregated"`, with identical data. The
          server no longer stores which client submitted presence updates.
          
          Previously, the `{client_name}` keys for these objects were the names of the
          different clients where the user was logged in, for example `website` or
          `ZulipDesktop`.
          
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/presence' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'last_update_id=5&history_limit_days=365&new_user_input=false&ping_only=false&slim_presence=false&status=active'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/presence', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'last_update_id=5&history_limit_days=365&new_user_input=false&ping_only=false&slim_presence=false&status=active',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/users/me/presence',
    data='last_update_id=5&history_limit_days=365&new_user_input=false&ping_only=false&slim_presence=false&status=active'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
