# BasicChannelBase

Type: BasicChannelBase

Object containing basic details about the channel.


Schema: [BasicChannelBase](/api/models/basicchannelbase.md)

- `stream_id` (optional)
  Type: integer
  
  The unique ID of the channel.
  

- `name` (optional)
  Type: string
  
  The name of the channel.
  

- `is_archived` (optional)
  Type: boolean
  
  A boolean indicating whether the channel is [archived](/help/archive-a-channel).
  
  **Changes**: New in Zulip 10.0 (feature level 315).
  Previously, this endpoint never returned archived channels.
  

- `description` (optional)
  Type: string
  
  The short description of the channel in [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format,
  intended to be used to prepopulate UI for editing a channel's
  description.
  
  See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
  

- `date_created` (optional)
  Type: integer
  
  The UNIX timestamp for when the channel was created, in UTC seconds.
  
  **Changes**: New in Zulip 4.0 (feature level 30).
  

- `creator_id` (optional)
  Type: integer; nullable
  
  The ID of the user who created this channel.
  
  A `null` value means the channel has no recorded creator, which is often
  because the channel is very old, was created during realm creation or
  because it was created via a data import tool or [management command][management-commands].
  
  **Changes**: New in Zulip 9.0 (feature level 254).
  
  [management-commands]: https://zulip.readthedocs.io/en/latest/production/management-commands.html
  

- `invite_only` (optional)
  Type: boolean
  
  Specifies whether the channel is private or not.
  Only people who have been invited can access a private channel.
  

- `rendered_description` (optional)
  Type: string
  
  The short description of the channel rendered as HTML, intended to
  be used when displaying the channel description in a UI.
  
  One should use the standard Zulip rendered_markdown CSS when
  displaying this content so that emoji, LaTeX, and other syntax
  work correctly. And any client-side security logic for
  user-generated message content should be applied when displaying
  this HTML as though it were the body of a Zulip message.
  

- `is_web_public` (optional)
  Type: boolean
  
  Whether the channel has been configured to allow unauthenticated
  access to its message history from the web.
  
  **Changes**: New in Zulip 2.1.0.
  

- `stream_post_policy` (optional)
  Type: integer
  
  A deprecated representation of a superset of the users who
  have permission to post messages to the channel available
  for backwards-compatibility. Clients should use
  `can_send_message_group` instead.
  
  It is an enum with the following possible values, corresponding
  to roles/system groups:
  
  - 1 = Any user can post.
  - 2 = Only administrators can post.
  - 3 = Only [full members][calc-full-member] can post.
  - 4 = Only moderators can post.
  
  **Changes**: Deprecated in Zulip 10.0 (feature level 333) and
  replaced by `can_send_message_group`, which supports finer
  resolution of configurations, resulting in this property being
  inaccurate following that transition.
  
  New in Zulip 3.0 (feature level 1), replacing the previous
  `is_announcement_only` boolean.
  
  [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
  
  
  deprecated: true

- `message_retention_days` (optional)
  Type: integer; nullable
  
  Number of days that messages sent to this channel will be stored
  before being automatically deleted by the [message retention
  policy](/help/message-retention-policy). There are two special values:
  
  - `null`, the default, means the channel will inherit the organization
    level setting.
  - `-1` encodes retaining messages in this channel forever.
  
  **Changes**: New in Zulip 3.0 (feature level 17).
  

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

- `history_public_to_subscribers` (optional)
  Type: boolean
  
  Whether the history of the channel is public to its subscribers.
  
  Currently always true for public channels (i.e. `"invite_only": false` implies
  `"history_public_to_subscribers": true`), but clients should not make that
  assumption, as we may change that behavior in the future.
  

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

- `first_message_id` (optional)
  Type: integer; nullable
  
  The ID of the first message in the channel.
  
  Intended to help clients determine whether they need to display
  UI like the "show all topics" widget that would suggest the channel
  has older history that can be accessed.
  
  Is `null` for channels with no message history.
  
  **Changes**: New in Zulip 2.1.0.
  

- `folder_id` (optional)
  Reference: [FolderId](/api/models/folderid.md); Type: FolderId; nullable
  
  The ID of the folder to which the channel belongs.
  
  Is `null` if channel does not belong to any folder.
  
  **Changes**: New in Zulip 11.0 (feature level 389).
  

- `is_recently_active` (optional)
  Type: boolean
  
  Whether the channel has recent message activity. Clients should use this to implement
  [hide inactive channels](/help/manage-inactive-channels) if
  `demote_inactive_streams` is enabled.
  
  **Changes**: New in Zulip 10.0 (feature level 323). Previously, clients implemented the
  demote_inactive_streams from local message history, resulting in a choppy loading
  experience.
  

- `is_announcement_only` (optional)
  Type: boolean
  
  Whether the given channel is announcement only or not.
  
  **Changes**: Deprecated in Zulip 3.0 (feature level 1). Clients
  should use `stream_post_policy` instead.
  
  
  deprecated: true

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

- `subscriber_count` (optional)
  Type: number
  
  The total number of non-deactivated users (including bots) who
  are subscribed to the channel. Clients are responsible for updating
  this value using `peer_add` and `peer_remove` events.
  
  The server's internals cannot guarantee this value is correctly
  synced with `peer_add` and `peer_remove` events for the channel. As
  a result, if a (rare) race occurs between a change in the channel's
  subscribers and fetching this value, it is possible for a client
  that is correctly following the events protocol to end up with a
  permanently off-by-one error in the channel's subscriber count.
  
  Clients are recommended to fetch full subscriber data for a channel
  in contexts where it is important to avoid this risk. The official
  web application, for example, uses this field primarily while
  waiting to fetch a given channel's full subscriber list from the
  server.
  
  **Changes**: New in Zulip 11.0 (feature level 394).
  