# Subscribe to a channel

`POST /users/me/subscriptions`

Subscribe one or more users to one or more channels.

If any of the specified channels do not exist, they are automatically
created. The initial [channel settings](/api/update-stream) will be determined
by the optional parameters, like `invite_only`, detailed below.

Note that the ability to subscribe oneself and/or other users
to a specified channel depends on the [channel's permissions
settings](/help/channel-permissions).

**Changes**: Before Zulip 10.0 (feature level 362),
subscriptions in archived channels could not be modified.

Before Zulip 10.0 (feature level 357), the
`can_subscribe_group` permission, which allows members of the
group to subscribe themselves to the channel, did not exist.

Before Zulip 10.0 (feature level 349), a user cannot subscribe
other users to a private channel without being subscribed
to that channel themselves. Now, If a user is part of
`can_add_subscribers_group`, they can subscribe themselves or other
users to a private channel without being subscribed to that channel.

Removed `stream_post_policy` and `is_announcement_only`
parameters in Zulip 10.0 (feature level 333), as permission to post
in the channel is now controlled by `can_send_message_group`.

Before Zulip 8.0 (feature level 208), if a user specified by the
[`principals`][principals-param] parameter was a deactivated user,
or did not exist, then an HTTP status code of 403 was returned with
`code: "UNAUTHORIZED_PRINCIPAL"` in the error response. As of this
feature level, an HTTP status code of 400 is returned with
`code: "BAD_REQUEST"` in the error response for these cases.

[principals-param]: /api/subscribe#parameter-principals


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
  Type: Array<object>
  
  An array of objects containing information about the
  channels that users will be subscribed to.
  
  For each channel, there must be a key `name` and value
  specifying the name of the channel. If a channel with that
  name does not exist, then a new channel is created.
  
  
  Example:
  
  ```json
  [
    {
      "name": "Verona",
      "description": "Italian city"
    }
  ]
  ```
  
  Items:
    Type: object
    
    Example:
    
    ```json
    {
      "no-description": {
        "value": {
          "name": "Verona"
        }
      },
      "with-description": {
        "value": {
          "name": "Verona",
          "description": "Italian city"
        }
      },
      "with-color": {
        "value": {
          "name": "Verona",
          "color": "#e79ab5"
        }
      }
    }
    ```
    
    - `name` (required)
      Type: string
      
      The name of the channel.
      
      Clients should use the `max_stream_name_length` returned by the
      [`POST /register`](/api/register-queue) endpoint to determine
      the maximum channel name length.
      
    
    - `description` (optional)
      Type: string
      
      The [description](/help/change-the-channel-description)
      to use for a new channel being created, in text/markdown format.
      
      See the help center article on [message
      formatting](/help/format-your-message-using-markdown)
      for details on Zulip-flavored Markdown.
      
      Clients should use the `max_stream_description_length` returned
      by the [`POST /register`](/api/register-queue) endpoint to
      determine the maximum channel description length.
      
    
    - `color` (optional)
      Type: string
      
      The hex value of the user's display color for the channel.
      The server will return an error if the value is not a valid
      hex color code.
      
      This color is only applied to subscriptions that are newly
      created by this request. Users who are already subscribed to
      the channel, or who were subscribed to it in the past, keep
      their existing display color. If this key is omitted, the
      server assigns each new subscriber a display color, preferring
      one that they are not already using for another channel.
      
      Some clients compute a placeholder color when displaying the
      current user's unsubscribed channels so that they don't all
      show up in a list with the same color. If a client does this,
      then it should pass the placeholder color here so that the
      channel's color doesn't change when the current user is
      subscribed.
      
    
    Additional properties: false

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

- `authorization_errors_fatal` (optional)
  Type: boolean
  
  A boolean specifying whether authorization errors (such as when the
  requesting user is not authorized to access a private channel) should be
  considered fatal or not. When `true`, an authorization error is reported
  as such. When set to `false`, the response will be a 200 and any channels
  where the request encountered an authorization error will be listed
  in the `unauthorized` key.
  
  
  default: true
  
  Example:
  
  ```json
  false
  ```

- `announce` (optional)
  Type: boolean
  
  If one of the channels specified did not exist previously and is thus created
  by this call, this determines whether [notification bot](/help/configure-automated-notices)
  will send an announcement about the new channel's creation.
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `invite_only` (optional)
  Type: boolean
  
  As described above, this endpoint will create a new channel if passed
  a channel name that doesn't already exist. This parameters and the ones
  that follow are used to request an initial configuration of a created
  channel; they are ignored for channels that already exist.
  
  This parameter determines whether any newly created channels will be
  private channels.
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `is_web_public` (optional)
  Type: boolean
  
  This parameter determines whether any newly created channels will be
  web-public channels.
  
  Note that creating web-public channels requires the
  `WEB_PUBLIC_STREAMS_ENABLED` [server setting][server-settings]
  to be enabled on the Zulip server in question, the organization
  to have enabled the `enable_spectator_access` realm setting, and
  the current use to have permission under the organization's
  `can_create_web_public_channel_group` realm setting.
  
  [server-settings]: https://zulip.readthedocs.io/en/stable/production/settings.html
  
  **Changes**: New in Zulip 5.0 (feature level 98).
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `is_default_stream` (optional)
  Type: boolean
  
  This parameter determines whether any newly created channels will be
  added as [default channels][default-channels] for new users joining
  the organization.
  
  [default-channels]: /help/set-default-channels-for-new-users
  
  **Changes**: New in Zulip 8.0 (feature level 200). Previously, default channel status
  could only be changed using the [dedicated API endpoint](/api/add-default-stream).
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `history_public_to_subscribers` (optional)
  Reference: [HistoryPublicToSubscribers](/api/models/historypublictosubscribers.md); Type: HistoryPublicToSubscribers
  
  Whether the channel's message history should be available to
  newly subscribed members, or users can only access messages
  they actually received while subscribed to the channel.
  
  Corresponds to the shared history option for
  [private channels](/help/channel-permissions#private-channels).
  
  
  Example:
  
  ```json
  false
  ```

- `message_retention_days` (optional)
  Reference: [MessageRetentionDays](/api/models/messageretentiondays.md); Type: string | integer
  
  Number of days that messages sent to this channel will be stored
  before being automatically deleted by the [message retention
  policy](/help/message-retention-policy). Two special string format
  values are supported:
  
  - `"realm_default"`: Return to the organization-level setting.
  - `"unlimited"`: Retain messages forever.
  
  **Changes**: Prior to Zulip 5.0 (feature level 91), retaining
  messages forever was encoded using `"forever"` instead of
  `"unlimited"`.
  
  New in Zulip 3.0 (feature level 17).
  
  
  Example:
  
  ```json
  "20"
  ```

- `default_push_notifications` (optional)
  Reference: [DefaultPushNotifications](/api/models/defaultpushnotifications.md); Type: DefaultPushNotifications
  
  Whether mobile push notifications will be enabled by default when a
  user first subscribes to this channel, potentially overriding the
  user's [default mobile notification
  setting](/help/channel-notifications#configure-default-notifications-for-all-channels)
  for channel messages.
  
  Because this default is applied only the first time a user
  subscribes, unsubscribing and resubscribing a user does not reset
  their preference to this channel default.
  
  Only organization administrators can set or modify this value.
  
  **Changes**: New in Zulip 13.0 (feature level 507).
  
  
  Example:
  
  ```json
  true
  ```

- `topics_policy` (optional)
  Reference: [TopicsPolicy](/api/models/topicspolicy.md); Type: TopicsPolicy
  
  Whether [named topics](/help/introduction-to-topics) and the empty
  topic (i.e., ["general chat" topic](/help/general-chat-topic))
  are enabled in this channel.
  
  - `"inherit"`: Messages can be sent to named topics in this channel,
    and the [organization-level `realm_topics_policy`][realm-topics-policy]
    is used for whether messages can be sent to the empty topic in this
    channel.
  - `"allow_empty_topic"`: Messages can be sent to both named topics and
    the empty topic in this channel.
  - `"disable_empty_topic"`: Messages can be sent to named topics in this
    channel, but the empty topic is disabled.
  - `"empty_topic_only"`: Messages can be sent to the empty topic in this
    channel, but named topics are disabled. See ["general chat"
    channels](/help/general-chat-channels).
  
  The `"empty_topic_only"` policy can only be set if all existing messages
  in the channel are already in the empty topic.
  
  When creating a new channel, if the `topics_policy` is not specified, the
  `"inherit"` option will be set.
  
  **Changes**: In Zulip 11.0 (feature level 404), the `"empty_topic_only"`
  option was added.
  
  New in Zulip 11.0 (feature level 392).
  
  [realm-topics-policy]: /help/require-topics#set-the-default-general-chat-topic-configuration
  
  
  enum: ["inherit","allow_empty_topic","disable_empty_topic","empty_topic_only"]
  
  Example:
  
  ```json
  "inherit"
  ```

- `can_add_subscribers_group` (optional)
  Reference: [ChannelCanAddSubscribersGroup](/api/models/channelcanaddsubscribersgroup.md); Type: integer | object & any

- `can_remove_subscribers_group` (optional)
  Reference: [CanRemoveSubscribersGroup](/api/models/canremovesubscribersgroup.md); Type: integer | object & any

- `can_administer_channel_group` (optional)
  Reference: [CanAdministerChannelGroup](/api/models/canadministerchannelgroup.md); Type: integer | object & any

- `can_delete_any_message_group` (optional)
  Reference: [CanDeleteAnyMessageGroup](/api/models/candeleteanymessagegroup.md); Type: integer | object & any

- `can_delete_own_message_group` (optional)
  Reference: [CanDeleteOwnMessageGroup](/api/models/candeleteownmessagegroup.md); Type: integer | object & any

- `can_move_messages_out_of_channel_group` (optional)
  Reference: [CanMoveMessagesOutOfChannelGroup](/api/models/canmovemessagesoutofchannelgroup.md); Type: integer | object & any

- `can_move_messages_within_channel_group` (optional)
  Reference: [CanMoveMessagesWithinChannelGroup](/api/models/canmovemessageswithinchannelgroup.md); Type: integer | object & any

- `can_send_message_group` (optional)
  Reference: [CanSendMessageGroup](/api/models/cansendmessagegroup.md); Type: integer | object & any

- `can_subscribe_group` (optional)
  Reference: [CanSubscribeGroup](/api/models/cansubscribegroup.md); Type: integer | object & any

- `can_resolve_topics_group` (optional)
  Reference: [CanResolveTopicsGroup](/api/models/canresolvetopicsgroup.md); Type: integer | object & any

- `can_create_topic_group` (optional)
  Reference: [CanCreateTopicGroup](/api/models/cancreatetopicgroup.md); Type: integer | object & any

- `folder_id` (optional)
  Type: integer
  
  This parameter adds the newly created channel to the specified
  [channel folder](/help/channel-folders).
  
  **Changes**: New in Zulip 11.0 (feature level 389).
  
  
  Example:
  
  ```json
  1
  ```

- `send_new_subscription_messages` (optional)
  Reference: [SendNewSubscriptionMessages](/api/models/sendnewsubscriptionmessages.md); Type: SendNewSubscriptionMessages
  
  Whether any other users newly subscribed via this request should be
  sent a direct message, from Notification Bot, notifying them about their
  new subscription.
  
  No direct messages are sent for any channels that are created as part of
  this request, regardless of the value of this parameter.
  
  The server will never send direct messages when the total number of users
  who were subscribed to channels in this request was more than the value
  of `max_bulk_subscription_messages`, which is available in the [`POST
  /register`](/api/register-queue) response.
  
  **Changes**: Before Zulip 11.0 (feature level 397), new subscribers
  were always sent a Notification Bot direct message, which was unduly
  expensive when bulk-subscribing thousands of users to a channel.
  
  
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
    "already_subscribed": {
      "1": [
        "testing-help"
      ]
    },
    "msg": "",
    "result": "success",
    "subscribed": {
      "2": [
        "testing-help"
      ]
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `subscribed` (optional)
    Type: object
    
    A dictionary where the key is the ID of the user and the value
    is a list of the names of the channels that user was subscribed
    to as a result of the request.
    
    **Changes**: Before Zulip 10.0 (feature level 289), the user
    keys were Zulip API email addresses, not user ID.
    
    
    Additional properties: 
      Type: Array<string>
      
      `{id}`: List of the names of the channels that were subscribed
      to as a result of the query.
      
      
      Items:
        Type: string
  
  - `already_subscribed` (optional)
    Type: object
    
    A dictionary where the key is the ID of the user and the value
    is a list of the names of the channels that where the user was
    not added as a subscriber in this request, because they were
    already a subscriber.
    
    **Changes**: Before Zulip 10.0 (feature level 289), the user
    keys were Zulip API email addresses, not user IDs.
    
    
    Additional properties: 
      Type: Array<string>
      
      `{id}`: List of the names of the channels that the user is
      already subscribed to.
      
      
      Items:
        Type: string
  
  - `unauthorized` (optional)
    Type: Array<string>
    
    A list of names of channels that the requesting user/bot was not
    authorized to subscribe to. Only present if `"authorization_errors_fatal": false`.
    
    
    Items:
      Type: string
  
  - `new_subscription_messages_sent` (optional)
    Type: boolean
    
    Only present if the parameter `send_new_subscription_messages`
    in the request was `true`.
    
    Whether Notification Bot DMs in fact sent to the added
    subscribers as requested by the `send_new_subscription_messages`
    parameter. Clients may find this value useful to communicate
    with users about the effect of this request.
    
    **Changes**: New in Zulip 11.0 (feature level 397).
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the requesting user does not have
  access to a private channel and `"authorization_errors_fatal": true`:
  
  
  Example:
  
  ```json
  {
    "msg": "Unable to access channel (private).",
    "result": "error",
    "code": "BAD_REQUEST"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/subscriptions' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'subscriptions=%5Bobject%20Object%5D&principals=11&authorization_errors_fatal=false&announce=true&invite_only=true&is_web_public=true&is_default_stream=true&history_public_to_subscribers=false&message_retention_days=20&default_push_notifications=true&topics_policy=inherit&folder_id=1&send_new_subscription_messages=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/subscriptions', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'subscriptions=%5Bobject%20Object%5D&principals=11&authorization_errors_fatal=false&announce=true&invite_only=true&is_web_public=true&is_default_stream=true&history_public_to_subscribers=false&message_retention_days=20&default_push_notifications=true&topics_policy=inherit&folder_id=1&send_new_subscription_messages=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/users/me/subscriptions',
    data='subscriptions=%5Bobject%20Object%5D&principals=11&authorization_errors_fatal=false&announce=true&invite_only=true&is_web_public=true&is_default_stream=true&history_public_to_subscribers=false&message_retention_days=20&default_push_notifications=true&topics_policy=inherit&folder_id=1&send_new_subscription_messages=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
