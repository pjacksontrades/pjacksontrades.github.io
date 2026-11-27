# Get subscribed channels

`GET /users/me/subscriptions`

Get all channels that the user is subscribed to.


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

- `include_subscribers` (query, string, optional) - Whether each returned channel object should include a `subscribers`
field containing a list of the user IDs of its subscribers.

Client apps supporting organizations with many thousands of users
should not pass `true`, because the full subscriber matrix may be
several megabytes of data. The `partial` value, combined with the
`subscriber_count` and fetching subscribers for individual channels as
needed, is recommended to support client app features where
channel subscriber data is useful.

If a client passes `partial` for this parameter, the server may,
for some channels, return a subset of the channel's subscribers
in the `partial_subscribers` field instead of the `subscribers` field,
which always contains the complete set of subscribers.

The server guarantees that it will always return a `subscribers`
field for channels with fewer than 250 total subscribers. When
returning a `partial_subscribers` field, the server guarantees
that all bot users and users active within the last 14 days will
be included. For other cases, the server may use its discretion
to determine which channels and users to include, balancing between
payload size and usefulness of the data provided to the client.

**Changes**: The `partial` value is new in Zulip 11.0 (feature level 412).

New in Zulip 2.1.0.

  Type: string
  
  default: "false"
  
  enum: ["true","false","partial"]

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
    "msg": "",
    "result": "success",
    "subscriptions": [
      {
        "audible_notifications": true,
        "color": "#e79ab5",
        "creator_id": null,
        "description": "A Scandinavian country",
        "desktop_notifications": true,
        "is_archived": false,
        "is_muted": false,
        "invite_only": false,
        "name": "Denmark",
        "pin_to_top": false,
        "web_left_sidebar_topics_order": 0,
        "push_notifications": false,
        "stream_id": 1,
        "subscribers": [
          7,
          10,
          11,
          12,
          14
        ]
      },
      {
        "audible_notifications": true,
        "color": "#e79ab5",
        "creator_id": 8,
        "description": "Located in the United Kingdom",
        "desktop_notifications": true,
        "is_archived": false,
        "is_muted": false,
        "invite_only": false,
        "name": "Scotland",
        "pin_to_top": false,
        "web_left_sidebar_topics_order": 0,
        "push_notifications": false,
        "stream_id": 3,
        "subscribers": [
          7,
          11,
          12,
          14
        ]
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `subscriptions` (required)
    Type: Array<Subscription>
    
    A list of dictionaries where each dictionary contains
    information about one of the subscribed channels.
    
    **Changes**: Removed `email_address` field from the dictionary
    in Zulip 8.0 (feature level 226).
    
    Removed `role` field from the dictionary
    in Zulip 6.0 (feature level 133).
    
    
    Items:
      Reference: [Subscription](/api/models/subscription.md); Type: Subscription
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/me/subscriptions?include_subscribers=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/subscriptions?include_subscribers=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/me/subscriptions?include_subscribers=true')
print(response.text)
```
