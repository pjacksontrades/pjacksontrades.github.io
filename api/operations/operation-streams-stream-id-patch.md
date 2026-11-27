# Update a channel

`PATCH /streams/{stream_id}`

Configure the channel with the ID `stream_id`. This endpoint supports
an organization administrator editing any property of a channel,
including:

- Channel [name](/help/rename-a-channel) and [description](/help/change-the-channel-description)
- Channel [permissions](/help/channel-permissions), including
  [privacy](/help/change-the-privacy-of-a-channel) and [who can
  send](/help/channel-posting-policy).

Note that an organization administrator's ability to change a
[private channel's permissions](/help/channel-permissions#private-channels)
depends on them being subscribed to the channel.

**Changes**: Before Zulip 10.0 (feature level 362), channel privacy could not be
edited for archived channels.

Removed `stream_post_policy` and `is_announcement_only`
parameters in Zulip 10.0 (feature level 333), as permission to post
in the channel is now controlled by `can_send_message_group`.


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

Request body: application/x-www-form-urlencoded

Type: object

- `description` (optional)
  Type: string
  
  The new [description](/help/change-the-channel-description) for
  the channel, in [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
  
  Clients should use the `max_stream_description_length` returned
  by the [`POST /register`](/api/register-queue) endpoint to
  determine the maximum channel description length.
  
  **Changes**: Removed unnecessary JSON-encoding of this parameter in
  Zulip 4.0 (feature level 64).
  
  
  Example:
  
  ```json
  "Discuss Italian history and travel destinations."
  ```

- `new_name` (optional)
  Type: string
  
  The new name for the channel.
  
  Clients should use the `max_stream_name_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum channel name length.
  
  **Changes**: Removed unnecessary JSON-encoding of this parameter in
  Zulip 4.0 (feature level 64).
  
  
  Example:
  
  ```json
  "Italy"
  ```

- `is_private` (optional)
  Type: boolean
  
  Change whether the channel is a private channel.
  
  
  Example:
  
  ```json
  true
  ```

- `is_web_public` (optional)
  Type: boolean
  
  Change whether the channel is a web-public channel.
  
  Note that creating web-public channels requires the
  `WEB_PUBLIC_STREAMS_ENABLED` [server setting][server-settings]
  to be enabled on the Zulip server in question, the organization
  to have enabled the `enable_spectator_access` realm setting, and
  the current use to have permission under the organization's
  `can_create_web_public_channel_group` realm setting.
  
  [server-settings]: https://zulip.readthedocs.io/en/stable/production/settings.html
  
  **Changes**: New in Zulip 5.0 (feature level 98).
  
  
  Example:
  
  ```json
  true
  ```

- `history_public_to_subscribers` (optional)
  Type: boolean
  
  Whether the channel's message history should be available to
  newly subscribed members, or users can only access messages
  they actually received while subscribed to the channel.
  
  Corresponds to the shared history option for
  [private channels](/help/channel-permissions#private-channels).
  
  It's an error for this parameter to be false for a public or
  web-public channel and when is_private is false.
  
  This can only be `false` if `can_create_topic_group` for the channel
  is the `role:everyone` [system group][system-groups].
  
  **Changes**: Before Zulip 6.0 (feature level 136), `history_public_to_subscribers`
  was silently ignored unless the request also contained either `is_private` or
  `is_web_public`.
  
  [system-groups]: /api/group-setting-values#system-groups
  
  
  Example:
  
  ```json
  false
  ```

- `is_default_stream` (optional)
  Type: boolean
  
  Add or remove the channel as a [default channel][default-channel]
  for new users joining the organization.
  
  [default-channel]: /help/set-default-channels-for-new-users
  
  **Changes**: New in Zulip 8.0 (feature level 200). Previously, default channel status
  could only be changed using the [dedicated API endpoint](/api/add-default-stream).
  
  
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

- `is_archived` (optional)
  Type: boolean
  
  A boolean indicating whether the channel is
  [archived](/help/archive-a-channel) or
  unarchived. Currently only allows unarchiving
  previously archived channels.
  
  **Changes**: New in Zulip 11.0 (feature level 388).
  
  
  Example:
  
  ```json
  true
  ```

- `folder_id` (optional)
  Type: integer; nullable
  
  ID of the new [channel folder](/help/channel-folders) to which the
  channel should belong.
  
  A `null` value indicates the user wants to remove the channel from its
  current channel folder.
  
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

- `can_add_subscribers_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to add subscribers to this
    channel expressed as an [update to a group-setting
    value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Users who can administer the channel or have similar realm-level
    permissions can add subscribers to a public channel regardless
    of the value of this setting.
    
    Users in this group need not be subscribed to a private channel to
    add subscribers to it.
    
    Note that a user must [have content access](/help/channel-permissions)
    to a channel and permission to administer the channel in order to
    modify this setting.
    
    **Changes**: New in Zulip 10.0 (feature level 342). Previously, there was no
    channel-level setting for this permission.
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_remove_subscribers_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to unsubscribe others from this
    channel expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Organization administrators can unsubscribe others from a channel as though
    they were in this group without being explicitly listed here.
    
    Note that a user must have metadata access to a channel and permission
    to administer the channel in order to modify this setting.
    
    **Changes**: Prior to Zulip 10.0 (feature level 349), channel administrators
    could not unsubscribe other users if they were not an organization
    administrator or part of `can_remove_subscribers_group`. Realm administrators
    were not allowed to unsubscribe other users from a private channel if they
    were not subscribed to that channel.
    
    Prior to Zulip 10.0 (feature level 320), this value was always the integer
    ID of a system group.
    
    Before Zulip 8.0 (feature level 197), the `can_remove_subscribers_group`
    setting was named `can_remove_subscribers_group_id`.
    
    New in Zulip 7.0 (feature level 161).
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_administer_channel_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to administer this channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Organization administrators can administer every channel as though they were
    in this group without being explicitly listed here.
    
    Note that a user must [have content access](/help/channel-permissions) to a
    channel in order to add other subscribers to the channel.
    
    **Changes**: Prior to Zulip 10.0 (feature level 349) a user needed to
    [have content access](/help/channel-permissions) to a channel in order
    to modify it. The exception to this rule was that organization
    administrators can edit channel names and descriptions without having
    full access to the channel.
    
    New in Zulip 10.0 (feature level 325). Prior to this
    change, the permission to administer channels was limited to realm
    administrators.
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_delete_any_message_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to delete any message in the channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Note that a user must [have content access](/help/channel-permissions) to a
    channel in order to delete any message in the channel.
    
    Users present in the organization-level `can_delete_any_message_group` setting
    can always delete any message in the channel if they
    [have content access](/help/channel-permissions) to that channel.
    
    **Changes**: New in Zulip 11.0 (feature level 407). Prior to this
    change, only the users in `can_delete_any_message_group` were able
    delete any message in the organization.
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_delete_own_message_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to delete the messages that they have
    sent in the channel expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Note that a user must [have content access](/help/channel-permissions) to a
    channel in order to delete their own message in the channel.
    
    Users with permission to delete any message in the channel
    and users present in the organization-level `can_delete_own_message_group` setting
    can always delete their own messages in the channel if they
    [have content access](/help/channel-permissions) to that channel.
    
    **Changes**: New in Zulip 11.0 (feature level 407). Prior to this
    change, only the users in the organization-level `can_delete_any_message_group`
    and `can_delete_own_message_group` settings were able delete their own messages in
    the organization.
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_move_messages_out_of_channel_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to move messages out of this channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Note that a user must [have content access](/help/channel-permissions) to a
    channel in order to move messages out of the channel.
    
    Channel administrators and users present in the organization-level
    `can_move_messages_between_channels_group` setting can always move messages
    out of the channel if they [have content access](/help/channel-permissions) to
    the channel.
    
    **Changes**: New in Zulip 11.0 (feature level 396). Prior to this
    change, only the users in `can_move_messages_between_channels_group` were able
    move messages between channels.
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_move_messages_within_channel_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to move messages within this channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Note that a user must [have content access](/help/channel-permissions) to a
    channel in order to move messages within the channel.
    
    Channel administrators and users present in the organization-level
    `can_move_messages_between_topics_group` setting can always move messages
    within the channel if they [have content access](/help/channel-permissions) to
    the channel.
    
    **Changes**: New in Zulip 11.0 (feature level 396). Prior to this
    change, only the users in `can_move_messages_between_topics_group` were able
    move messages between topics of a channel.
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_send_message_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to post in this channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Note that a user must have metadata access to a channel and permission
    to administer the channel in order to modify this setting.
    
    Note that using this permission to send a message to a new topic requires
    also having permission to create new topics in the channel.
    
    **Changes**: New in Zulip 10.0 (feature level 333). Previously
    `stream_post_policy` field used to control the permission to
    post in the channel.
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_subscribe_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to subscribe themselves to this channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Everyone, excluding guests, can subscribe to any public channel
    irrespective of this setting.
    
    Users in this group can subscribe to a private channel as well.
    
    Note that a user must [have content access](/help/channel-permissions)
    to a channel and permission to administer the channel in order to
    modify this setting.
    
    **Changes**: New in Zulip 10.0 (feature level 357).
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_resolve_topics_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to resolve topics in this channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    
    Users who have similar realm-level permissions can resolve topics
    in a channel regardless of the value of this setting.
    
    **Changes**: New in Zulip 11.0 (feature level 402).
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_create_topic_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to create new topics in this channel
    expressed as an [update to a group-setting value][update-group-setting].
    
    Note that using this permission requires also having permission to send
    messages in the channel.
    
    For [private channels with protected history](/help/channel-permissions#private-channels),
    this setting can only be set to `role:everyone` [system group][system-groups].
    
    **Changes**: New in Zulip 12.0 (feature level 441). Previously, if you
    could send messages in a channel, you could create topics in the channel.
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [InvalidChannelError](/api/models/invalidchannelerror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the supplied channel does not exist:
    

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when invalid combination of channel permission
    parameters are passed:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Invalid parameters",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when trying to set moderation request channel to
    be public:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "A moderation request channel cannot be public.",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/streams/1' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'description=Discuss%20Italian%20history%20and%20travel%20destinations.&new_name=Italy&is_private=true&is_web_public=true&history_public_to_subscribers=false&is_default_stream=false&message_retention_days=20&default_push_notifications=true&is_archived=true&folder_id=1&topics_policy=inherit&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/streams/1', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'description=Discuss%20Italian%20history%20and%20travel%20destinations.&new_name=Italy&is_private=true&is_web_public=true&history_public_to_subscribers=false&is_default_stream=false&message_retention_days=20&default_push_notifications=true&is_archived=true&folder_id=1&topics_policy=inherit&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/streams/1',
    data='description=Discuss%20Italian%20history%20and%20travel%20destinations.&new_name=Italy&is_private=true&is_web_public=true&history_public_to_subscribers=false&is_default_stream=false&message_retention_days=20&default_push_notifications=true&is_archived=true&folder_id=1&topics_policy=inherit&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=15'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
