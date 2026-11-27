# Update a subscription setting

`PATCH /users/me/subscriptions/{stream_id}`

Update the current user's personal settings for a specific channel they
are subscribed to. These settings include [color](/help/change-the-color-of-a-channel),
[muting](/help/mute-a-channel), [pinning](/help/pin-a-channel)
and [per-channel notification settings](/help/channel-notifications).

This is a single channel alternative to the bulk endpoint:
[`POST /users/me/subscriptions/properties`](/api/update-subscription-settings).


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

- `stream_id` (path, integer, required) - The ID of the channel to access.

  Type: integer

Request body: application/x-www-form-urlencoded (required)

Type: object

- `property` (required)
  Reference: [SubscriptionProperty](/api/models/subscriptionproperty.md); Type: SubscriptionProperty
  
  One of the channel properties described below:
  
  - `"color"`: The hex value of the user's display color for the channel.
  
  - `"is_muted"`: Whether the channel is [muted](/help/mute-a-channel).<br>
    **Changes**: As of Zulip 6.0 (feature level 139), updating either
    `"is_muted"` or `"in_home_view"` generates two [subscription update
    events](/api/get-events#subscription-update), one for each property,
    that are sent to clients. Prior to this feature level, updating either
    property only generated a subscription update event for
    `"in_home_view"`. <br>
    Prior to Zulip 2.1.0, this feature was represented
    by the more confusingly named `"in_home_view"` (with the
    opposite value: `in_home_view=!is_muted`); for
    backwards-compatibility, modern Zulip still accepts that property.
  
  - `"pin_to_top"`: Whether to pin the channel at the top of the channel list.
  
  - `"desktop_notifications"`: Whether to show desktop notifications
    for all messages sent to the channel.
  
  - `"audible_notifications"`: Whether to play a sound
    notification for all messages sent to the channel.
  
  - `"push_notifications"`: Whether to trigger a mobile push
    notification for all messages sent to the channel.
  
  - `"email_notifications"`: Whether to trigger an email
    notification for all messages sent to the channel.
  
  - `"wildcard_mentions_notify"`: Whether wildcard mentions trigger
    notifications as though they were personal mentions in this channel.
  
  - `"web_left_sidebar_topics_order"`: Whether the web/desktop
    application's left sidebar lists the channel's resolved topics
    after its unresolved ones: 0 to follow the user's
    `web_left_sidebar_topics_order` setting, 1 for all topics in
    order of recent activity, 2 for resolved topics after unresolved
    topics.<br>
    **Changes**: New in Zulip 14.0 (feature level 525).
  
  
  enum: ["color","is_muted","in_home_view","pin_to_top","desktop_notifications","audible_notifications","push_notifications","email_notifications","wildcard_mentions_notify","web_left_sidebar_topics_order"]
  
  Example:
  
  ```json
  "pin_to_top"
  ```

- `value` (required)
  Reference: [SubscriptionPropertyValue](/api/models/subscriptionpropertyvalue.md); Type: boolean | integer | string
  
  The new value of the property being modified.
  
  If the property is `"color"`, then `value` is a string
  representing the hex value of the user's display
  color for the channel. If the property is
  `"web_left_sidebar_topics_order"`, then `value` is an integer.
  For all other above properties, `value` is a boolean.
  
  **Changes**: Integer values are new in Zulip 14.0 (feature level 525).
  
  
  Example:
  
  ```json
  "true"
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

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/users/me/subscriptions/1' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'property=pin_to_top&value=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/subscriptions/1', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'property=pin_to_top&value=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/users/me/subscriptions/1',
    data='property=pin_to_top&value=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
