# Create a channel

`POST /channels/create`

Create a new [channel](/help/create-channels), and optionally subscribe
users to the newly created channel.

The initial [channel settings](/api/update-stream) will be determined
by the optional parameters, like `invite_only`, detailed below.

**Changes**: New in Zulip 11.0 (feature level 417). Previously, this was
only possible via the [`POST /api/subscribe`](/api/subscribe) endpoint,
which handles both channel subscription and creation.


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

- `name` (required)
  Type: string
  
  The name of the new channel.
  
  Clients should use the `max_stream_name_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum channel name length.
  
  
  Example:
  
  ```json
  "music"
  ```

- `description` (optional)
  Type: string
  
  The [description](/help/change-the-channel-description)
  to use for the new channel being created, in text/markdown format.
  
  Clients should use the `max_stream_description_length` returned
  by the [`POST /register`](/api/register-queue) endpoint to
  determine the maximum channel description length.
  
  
  Example:
  
  ```json
  "Channel for discussing all things music!"
  ```

- `subscribers` (required)
  Type: Array<integer>
  
  A list of user IDs of the users to be subscribed to the new channel.
  
  
  Example:
  
  ```json
  [
    17,
    12
  ]
  ```
  
  Items:
    Type: integer

- `announce` (optional)
  Type: boolean
  
  This determines whether [notification bot](/help/configure-automated-notices)
  will send an announcement about the new channel's creation.
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `invite_only` (optional)
  Type: boolean
  
  This parameter and the ones that follow are used to request an initial
  configuration of the new channel.
  
  This parameter determines whether the newly created channel will be
  a [private channel](/help/channel-permissions#private-channels).
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `is_web_public` (optional)
  Type: boolean
  
  This parameter determines whether the newly created channel will be
  a web-public channel.
  
  Note that creating web-public channels requires the
  `WEB_PUBLIC_STREAMS_ENABLED` [server setting][server-settings]
  to be enabled on the Zulip server in question, the organization
  to have enabled the `enable_spectator_access` realm setting, and
  the current user to have permission under the organization's
  `can_create_web_public_channel_group` realm setting.
  
  [server-settings]: https://zulip.readthedocs.io/en/stable/production/settings.html
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `is_default_stream` (optional)
  Type: boolean
  
  This parameter determines whether the newly created channel will be
  added as a [default channel][default-channels] for new users joining
  the organization.
  
  [default-channels]: /help/set-default-channels-for-new-users
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `folder_id` (optional)
  Type: integer
  
  This parameter adds the newly created channel to the specified
  [channel folder](/help/channel-folders).
  
  **Changes**: New in Zulip 11.0 (feature level 389).
  
  
  Example:
  
  ```json
  1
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

- `can_add_subscribers_group` (optional)
  Reference: [ChannelCanAddSubscribersGroup](/api/models/channelcanaddsubscribersgroup.md); Type: integer | object & any

- `can_create_topic_group` (optional)
  Reference: [CanCreateTopicGroup](/api/models/cancreatetopicgroup.md); Type: integer | object & any

- `can_delete_any_message_group` (optional)
  Reference: [CanDeleteAnyMessageGroup](/api/models/candeleteanymessagegroup.md); Type: integer | object & any

- `can_delete_own_message_group` (optional)
  Reference: [CanDeleteOwnMessageGroup](/api/models/candeleteownmessagegroup.md); Type: integer | object & any

- `can_remove_subscribers_group` (optional)
  Reference: [CanRemoveSubscribersGroup](/api/models/canremovesubscribersgroup.md); Type: integer | object & any

- `can_administer_channel_group` (optional)
  Reference: [CanAdministerChannelGroup](/api/models/canadministerchannelgroup.md); Type: integer | object & any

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

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & object

Example:

```json
{
  "result": "success",
  "msg": "",
  "id": 50
}
```

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: object
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `id` (optional)
    Type: integer
    
    The ID of the newly created channel.
  
  Additional properties: false

- 409: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON error response for when a channel with the submitted
  name already exists.
  
  
  Example:
  
  ```json
  {
    "result": "error",
    "msg": "Channel 'discussions' already exists",
    "code": "CHANNEL_ALREADY_EXISTS"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/channels/create' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=music&description=Channel%20for%20discussing%20all%20things%20music%21&subscribers=17&subscribers=12&announce=true&invite_only=true&is_web_public=true&is_default_stream=true&folder_id=1&topics_policy=inherit&history_public_to_subscribers=false&message_retention_days=20&default_push_notifications=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/channels/create', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=music&description=Channel%20for%20discussing%20all%20things%20music%21&subscribers=17&subscribers=12&announce=true&invite_only=true&is_web_public=true&is_default_stream=true&folder_id=1&topics_policy=inherit&history_public_to_subscribers=false&message_retention_days=20&default_push_notifications=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/channels/create',
    data='name=music&description=Channel%20for%20discussing%20all%20things%20music%21&subscribers=17&subscribers=12&announce=true&invite_only=true&is_web_public=true&is_default_stream=true&folder_id=1&topics_policy=inherit&history_public_to_subscribers=false&message_retention_days=20&default_push_notifications=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
