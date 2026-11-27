# Bulk update subscription settings

`POST /users/me/subscriptions/properties`

Update the current user's personal settings for channels they are
subscribed to. These settings include [color](/help/change-the-color-of-a-channel),
[muting](/help/mute-a-channel), [pinning](/help/pin-a-channel)
and [per-channel notification settings](/help/channel-notifications).

There is a single channel alternative to this bulk endpoint:
[`POST /users/me/subscriptions/{stream_id}`](/api/update-subscription-property).

**Changes**: Prior to Zulip 5.0 (feature level 111), the response object
included the `subscription_data` in the request. The endpoint now returns
the more ergonomic [`ignored_parameters_unsupported`][ignored-parameters]
array instead.

[ignored-parameters]: /api/rest-error-handling#ignored-parameters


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

- `subscription_data` (required)
  Type: Array<object>
  
  A list of objects that describe the changes that should be applied in
  each subscription. Each object represents a subscription, and must have
  a `stream_id` key that identifies the channel, as well as the `property`
  being modified and its new `value`.
  
  
  Example:
  
  ```json
  [
    {
      "stream_id": 1,
      "property": "pin_to_top",
      "value": true
    },
    {
      "stream_id": 3,
      "property": "color",
      "value": "#f00f00"
    }
  ]
  ```
  
  Items:
    Type: object
    
    Example:
    
    ```json
    {
      "stream_id": 2,
      "property": "is_muted",
      "value": true
    }
    ```
    
    - `stream_id` (required)
      Type: integer
      
      The unique ID of a channel.
      
    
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
    
    Additional properties: false

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

allOf:
  Reference: [IgnoredParametersSuccess](/api/models/ignoredparameterssuccess.md); Type: JsonResponseBase & any & any
  
  **Changes**: The [`ignored_parameters_unsupported`][ignored_params]
  array was added as a possible return value for all REST API endpoint
  JSON success responses in Zulip 7.0 (feature level 167).
  
  Previously, it was added to
  [`POST /users/me/subscriptions/properties`](/api/update-subscription-settings)
  in Zulip 5.0 (feature level 111) and to
  [`PATCH /realm/user_settings_defaults`](/api/update-realm-user-settings-defaults)
  in Zulip 5.0 (feature level 96). The feature was introduced in Zulip 5.0
  (feature level 78) as a return value for the
  [`PATCH /settings`](/api/update-settings) endpoint.
  
  A typical successful JSON response with ignored parameters may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  
  
  Example:
  
  ```json
  {
    "ignored_parameters_unsupported": [
      "invalid_param_1",
      "invalid_param_2"
    ],
    "msg": "",
    "result": "success"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/subscriptions/properties' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'subscription_data=%5Bobject%20Object%5D&subscription_data=%5Bobject%20Object%5D'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/subscriptions/properties', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'subscription_data=%5Bobject%20Object%5D&subscription_data=%5Bobject%20Object%5D',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/users/me/subscriptions/properties',
    data='subscription_data=%5Bobject%20Object%5D&subscription_data=%5Bobject%20Object%5D'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
