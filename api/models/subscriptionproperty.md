# SubscriptionProperty

Type: SubscriptionProperty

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


Schema: [SubscriptionProperty](/api/models/subscriptionproperty.md)

enum: ["color","is_muted","in_home_view","pin_to_top","desktop_notifications","audible_notifications","push_notifications","email_notifications","wildcard_mentions_notify","web_left_sidebar_topics_order"]

Example:

```json
"pin_to_top"
```