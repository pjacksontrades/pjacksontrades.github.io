# Update realm-level defaults of user settings

`PATCH /realm/user_settings_defaults`

Change the [default values of settings][new-user-defaults] for new users
joining the organization. Essentially all
[personal preference settings](/api/update-settings) are supported.

This feature can be invaluable for customizing Zulip's default
settings for notifications or UI to be appropriate for how the
organization is using Zulip. (Note that this only supports
personal preference settings, like when to send push
notifications or what emoji set to use, not profile or
identity settings that naturally should be different for each user).

Note that this endpoint cannot, at present, be used to modify
settings for existing users in any way.

**Changes**: Removed `dense_mode` setting in Zulip 10.0 (feature level 364)
as we now have `web_font_size_px` and `web_line_height_percent`
settings for more control.

New in Zulip 5.0 (feature level 96). If any parameters sent in the
request are not supported by this endpoint, an
[`ignored_parameters_unsupported`][ignored-parameters] array will
be returned in the JSON success response.

[new-user-defaults]: /help/configure-default-new-user-settings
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

Request body: application/x-www-form-urlencoded

Type: object

- `starred_message_counts` (optional)
  Type: boolean
  
  Whether clients should display the [number of starred
  messages](/help/star-a-message#display-the-number-of-starred-messages).
  
  
  Example:
  
  ```json
  true
  ```

- `receives_typing_notifications` (optional)
  Type: boolean
  
  Whether the user is configured to receive typing notifications from other users.
  The server will only deliver typing notifications events to users who for whom this
  is enabled.
  
  **Changes**: New in Zulip 9.0 (feature level 253). Previously, there were
  only options to disable sending typing notifications.
  
  
  Example:
  
  ```json
  true
  ```

- `web_suggest_update_timezone` (optional)
  Type: boolean
  
  Whether the user should be shown an alert, offering to update their
  [profile time zone](/help/change-your-timezone), when the time displayed
  for the profile time zone differs from the current time displayed by the
  time zone configured on their device.
  
  **Changes**: New in Zulip 10.0 (feature level 329).
  
  
  Example:
  
  ```json
  true
  ```

- `fluid_layout_width` (optional)
  Type: boolean
  
  Whether to use the [maximum available screen width](/help/enable-full-width-display)
  for the web app's center panel (message feed, recent conversations) on wide screens.
  
  
  Example:
  
  ```json
  true
  ```

- `high_contrast_mode` (optional)
  Type: boolean
  
  This setting is reserved for use to control variations in Zulip's design
  to help visually impaired users.
  
  
  Example:
  
  ```json
  true
  ```

- `web_mark_read_on_scroll_policy` (optional)
  Type: integer
  
  Whether or not to mark messages as read when the user scrolls through their
  feed.
  
  - 1 - Always
  - 2 - Only in conversation views
  - 3 - Never
  
  **Changes**: New in Zulip 7.0 (feature level 175). Previously, there was no
  way for the user to configure this behavior on the web, and the Zulip web and
  desktop apps behaved like the "Always" setting when marking messages as read.
  
  
  enum: [1,2,3]
  
  Example:
  
  ```json
  1
  ```

- `web_channel_default_view` (optional)
  Type: integer
  
  Web/desktop app setting controlling the default navigation
  behavior when clicking on a channel link.
  
  - 1 - Top topic in the channel
  - 2 - Channel feed
  - 3 - List of topics
  - 4 - Top unread topic in channel
  
  **Changes**: The "Top unread topic in channel" is new in Zulip 11.0
  (feature level 401).
  
  The "List of topics" option is new in Zulip 11.0 (feature level 383).
  
  New in Zulip 9.0 (feature level 269). Previously, this
  was not configurable, and every user had the "Channel feed" behavior.
  
  
  enum: [1,2,3,4]
  
  Example:
  
  ```json
  1
  ```

- `web_font_size_px` (optional)
  Type: integer
  
  User-configured primary `font-size` for the web application, in pixels.
  
  **Changes**: New in Zulip 9.0 (feature level 245). Previously, font size was
  only adjustable via browser zoom. Note that this setting was not fully
  implemented at this feature level.
  
  
  Example:
  
  ```json
  14
  ```

- `web_line_height_percent` (optional)
  Type: integer
  
  User-configured primary `line-height` for the web application, in percent, so a
  value of 120 represents a `line-height` of 1.2.
  
  **Changes**: New in Zulip 9.0 (feature level 245). Previously, line height was
  not user-configurable. Note that this setting was not fully implemented at this
  feature level.
  
  
  Example:
  
  ```json
  122
  ```

- `color_scheme` (optional)
  Type: integer
  
  Controls which [color theme](/help/dark-theme) to use.
  
  - 1 - Automatic
  - 2 - Dark theme
  - 3 - Light theme
  
  Automatic detection is implementing using the standard `prefers-color-scheme`
  media query.
  
  
  enum: [1,2,3]
  
  Example:
  
  ```json
  1
  ```

- `enable_drafts_synchronization` (optional)
  Type: boolean
  
  A boolean parameter to control whether synchronizing drafts is enabled for
  the user. When synchronization is disabled, all drafts stored in the server
  will be automatically deleted from the server.
  
  This does not do anything (like sending events) to delete local copies of
  drafts stored in clients.
  
  
  Example:
  
  ```json
  true
  ```

- `translate_emoticons` (optional)
  Type: boolean
  
  Whether to [translate emoticons to emoji](/help/configure-emoticon-translations)
  in messages the user sends.
  
  
  Example:
  
  ```json
  true
  ```

- `display_emoji_reaction_users` (optional)
  Type: boolean
  
  Whether to display the names of reacting users on a message.
  
  When enabled, clients should display the names of reacting users, rather than
  a count, for messages with few total reactions. The ideal cutoff may depend on
  the space available for displaying reactions; the official web application
  displays names when 3 or fewer total reactions are present with this setting
  enabled.
  
  **Changes**: New in Zulip 6.0 (feature level 125).
  
  
  Example:
  
  ```json
  false
  ```

- `web_home_view` (optional)
  Type: string
  
  The [home view](/help/configure-home-view) used when opening a new
  Zulip web app window or hitting the `Esc` keyboard shortcut repeatedly.
  
  - "recent" - Recent conversations view
  - "inbox" - Inbox view
  - "all_messages" - Combined feed view
  
  **Changes**: Before Zulip 12.0 (feature level 454), the Recent
  view had `"recent_topics"` as its string encoding.
  
  New in Zulip 8.0 (feature level 219). Previously, this was
  called `default_view`, which was new in Zulip 4.0 (feature level 42).
  
  
  Example:
  
  ```json
  "all_messages"
  ```

- `web_escape_navigates_to_home_view` (optional)
  Type: boolean
  
  Whether the escape key navigates to the
  [configured home view](/help/configure-home-view).
  
  **Changes**: New in Zulip 8.0 (feature level 219). Previously, this was called
  `escape_navigates_to_default_view`, which was new in Zulip 5.0 (feature level 107).
  
  
  Example:
  
  ```json
  true
  ```

- `left_side_userlist` (optional)
  Type: boolean
  
  Whether the users list on left sidebar in narrow windows.
  
  This feature is not heavily used and is likely to be reworked.
  
  
  Example:
  
  ```json
  true
  ```

- `emojiset` (optional)
  Type: string
  
  The user's configured [emoji set](/help/emoji-and-emoticons#use-emoticons),
  used to display emoji to the user everywhere they appear in the UI.
  
  - "google" - Google
  - "twitter" - Twitter
  - "text" - Plain text
  
  
  Example:
  
  ```json
  "google"
  ```

- `demote_inactive_streams` (optional)
  Type: integer
  
  Whether to [hide inactive channels](/help/manage-inactive-channels) in the left sidebar.
  
  - 1 - Automatic
  - 2 - Always
  - 3 - Never
  
  
  enum: [1,2,3]
  
  Example:
  
  ```json
  1
  ```

- `user_list_style` (optional)
  Type: integer
  
  The style selected by the user for the right sidebar user list.
  
  - 1 - Compact
  - 2 - With status
  - 3 - With avatar and status
  
  **Changes**: New in Zulip 6.0 (feature level 141).
  
  
  enum: [1,2,3]
  
  Example:
  
  ```json
  1
  ```

- `web_animate_image_previews` (optional)
  Type: string
  
  Controls how animated images should be played in the message feed in the web/desktop application.
  
  - "always" - Always play the animated images in the message feed.
  - "on_hover" - Play the animated images on hover over them in the message feed.
  - "never" - Never play animated images in the message feed.
  
  **Changes**: New in Zulip 9.0 (feature level 275). Previously, animated images
  always used to play in the message feed by default. This setting controls this
  behaviour.
  
  
  enum: ["always","on_hover","never"]
  
  Example:
  
  ```json
  "on_hover"
  ```

- `web_stream_unreads_count_display_policy` (optional)
  Type: integer
  
  Configuration for which channels should be displayed with a numeric unread count in the left sidebar.
  Channels that do not have an unread count will have a simple dot indicator for whether there are any
  unread messages.
  
  - 1 - All channels
  - 2 - Unmuted channels and topics
  - 3 - No channels
  
  **Changes**: New in Zulip 8.0 (feature level 210).
  
  
  enum: [1,2,3]
  
  Example:
  
  ```json
  2
  ```

- `hide_ai_features` (optional)
  Type: boolean
  
  Controls whether user wants AI features like topic summarization to
  be hidden in all Zulip clients.
  
  **Changes**: New in Zulip 10.0 (feature level 350).
  

- `web_inbox_show_channel_folders` (optional)
  Type: boolean
  
  Determines whether [channel folders](/help/channel-folders)
  are used to organize how conversations with unread messages
  are displayed in the web/desktop application's Inbox view.
  
  **Changes**: New in Zulip 12.0 (feature level 431).
  
  
  Example:
  
  ```json
  true
  ```

- `web_left_sidebar_topics_order` (optional)
  Type: integer
  
  Whether the web/desktop application's left sidebar lists a
  channel's resolved topics after its unresolved ones.
  Subscriptions can override this per channel with the
  subscription property of the same name.
  
  - 1 - All topics in order of recent activity
  - 2 - Resolved topics after unresolved topics
  
  **Changes**: New in Zulip 14.0 (feature level 525).
  
  
  enum: [1,2]
  
  Example:
  
  ```json
  1
  ```

- `web_left_sidebar_show_channel_folders` (optional)
  Type: boolean
  
  Determines whether [channel folders](/help/channel-folders)
  are used to organize how channels are displayed in the
  web/desktop application's left sidebar.
  
  **Changes**: New in Zulip 11.0 (feature level 411).
  
  
  Example:
  
  ```json
  true
  ```

- `web_left_sidebar_unreads_count_summary` (optional)
  Type: boolean
  
  Determines whether the web/desktop application's left sidebar displays
  the unread message count summary.
  
  **Changes**: New in Zulip 11.0 (feature level 398).
  
  
  Example:
  
  ```json
  true
  ```

- `enable_stream_desktop_notifications` (optional)
  Type: boolean
  
  Enable visual desktop notifications for channel messages.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_stream_email_notifications` (optional)
  Type: boolean
  
  Enable email notifications for channel messages.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_stream_push_notifications` (optional)
  Type: boolean
  
  Enable mobile notifications for channel messages.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_stream_audible_notifications` (optional)
  Type: boolean
  
  Enable audible desktop notifications for channel messages.
  
  
  Example:
  
  ```json
  true
  ```

- `notification_sound` (optional)
  Type: string
  
  Notification sound name.
  
  
  Example:
  
  ```json
  "ding"
  ```

- `enable_desktop_notifications` (optional)
  Type: boolean
  
  Enable visual desktop notifications for direct messages and @-mentions.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_sounds` (optional)
  Type: boolean
  
  Enable audible desktop notifications for direct messages and
  @-mentions.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_followed_topic_desktop_notifications` (optional)
  Type: boolean
  
  Enable visual desktop notifications for messages sent to followed topics.
  
  **Changes**: New in Zulip 8.0 (feature level 189).
  
  
  Example:
  
  ```json
  true
  ```

- `enable_followed_topic_email_notifications` (optional)
  Type: boolean
  
  Enable email notifications for messages sent to followed topics.
  
  **Changes**: New in Zulip 8.0 (feature level 189).
  
  
  Example:
  
  ```json
  true
  ```

- `enable_followed_topic_push_notifications` (optional)
  Type: boolean
  
  Enable push notifications for messages sent to followed topics.
  
  **Changes**: New in Zulip 8.0 (feature level 189).
  
  
  Example:
  
  ```json
  false
  ```

- `enable_followed_topic_audible_notifications` (optional)
  Type: boolean
  
  Enable audible desktop notifications for messages sent to followed topics.
  
  **Changes**: New in Zulip 8.0 (feature level 189).
  
  
  Example:
  
  ```json
  false
  ```

- `email_notifications_batching_period_seconds` (optional)
  Type: integer
  
  The duration (in seconds) for which the server should wait to batch
  email notifications before sending them.
  
  
  Example:
  
  ```json
  120
  ```

- `enable_offline_email_notifications` (optional)
  Type: boolean
  
  Enable email notifications for direct messages and @-mentions received
  when the user is offline.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_offline_push_notifications` (optional)
  Type: boolean
  
  Enable mobile notification for direct messages and @-mentions received
  when the user is offline.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_online_push_notifications` (optional)
  Type: boolean
  
  Enable mobile notification for direct messages and @-mentions received
  when the user is online.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_digest_emails` (optional)
  Type: boolean
  
  Enable digest emails when the user is away.
  
  
  Example:
  
  ```json
  true
  ```

- `message_content_in_email_notifications` (optional)
  Type: boolean
  
  Include the message's content in email notifications for new messages.
  
  
  Example:
  
  ```json
  true
  ```

- `pm_content_in_desktop_notifications` (optional)
  Type: boolean
  
  Include content of direct messages in desktop notifications.
  
  
  Example:
  
  ```json
  true
  ```

- `wildcard_mentions_notify` (optional)
  Type: boolean
  
  Whether wildcard mentions (E.g. @**all**) should send notifications
  like a personal mention.
  
  
  Example:
  
  ```json
  true
  ```

- `enable_followed_topic_wildcard_mentions_notify` (optional)
  Type: boolean
  
  Whether wildcard mentions (e.g., @**all**) in messages sent to followed topics
  should send notifications like a personal mention.
  
  **Changes**: New in Zulip 8.0 (feature level 189).
  
  
  Example:
  
  ```json
  true
  ```

- `desktop_icon_count_display` (optional)
  Type: integer
  
  Unread count badge (appears in desktop sidebar and browser tab)
  
  - 1 - All unread messages
  - 2 - DMs, mentions, and followed topics
  - 3 - DMs and mentions
  - 4 - None
  
  **Changes**: In Zulip 8.0 (feature level 227), added `DMs, mentions, and followed
  topics` option, renumbering the options to insert it in order.
  
  
  enum: [1,2,3,4]
  
  Example:
  
  ```json
  1
  ```

- `realm_name_in_email_notifications_policy` (optional)
  Type: integer
  
  Whether to [include organization name in subject of message notification
  emails](/help/email-notifications#include-organization-name-in-subject-line).
  
  - 1 - Automatic
  - 2 - Always
  - 3 - Never
  
  **Changes**: New in Zulip 7.0 (feature level 168), replacing the
  previous `realm_name_in_notifications` boolean;
  `true` corresponded to `Always`, and `false` to `Never`.
  
  
  enum: [1,2,3]
  
  Example:
  
  ```json
  1
  ```

- `automatically_follow_topics_policy` (optional)
  Type: integer
  
  Which [topics to follow automatically](/help/mute-a-topic).
  
  - 1 - Topics the user participates in
  - 2 - Topics the user sends a message to
  - 3 - Topics the user starts
  - 4 - Never
  
  **Changes**: New in Zulip 8.0 (feature level 214).
  
  
  enum: [1,2,3,4]
  
  Example:
  
  ```json
  1
  ```

- `automatically_unmute_topics_in_muted_streams_policy` (optional)
  Type: integer
  
  Which [topics to unmute automatically in muted channels](/help/mute-a-topic).
  
  - 1 - Topics the user participates in
  - 2 - Topics the user sends a message to
  - 3 - Topics the user starts
  - 4 - Never
  
  **Changes**: New in Zulip 8.0 (feature level 214).
  
  
  enum: [1,2,3,4]
  
  Example:
  
  ```json
  1
  ```

- `automatically_follow_topics_where_mentioned` (optional)
  Type: boolean
  
  Whether the server will automatically mark the user as following
  topics where the user is mentioned.
  
  **Changes**: New in Zulip 8.0 (feature level 235).
  
  
  Example:
  
  ```json
  true
  ```

- `resolved_topic_notice_auto_read_policy` (optional)
  Type: string
  
  Controls whether the resolved-topic notices are marked as read.
  
  - "always" - Always mark resolved-topic notices as read.
  - "except_followed" - Mark resolved-topic notices as read in topics not followed by the user.
  - "never" - Never mark resolved-topic notices as read.
  
  **Changes**: New in Zulip 11.0 (feature level 385).
  
  
  enum: ["always","except_followed","never"]
  
  Example:
  
  ```json
  "except_followed"
  ```

- `presence_enabled` (optional)
  Type: boolean
  
  Display the presence status to other users when online.
  
  
  Example:
  
  ```json
  true
  ```

- `enter_sends` (optional)
  Type: boolean
  
  Whether pressing Enter in the compose box sends a message
  (or saves a message edit).
  
  
  Example:
  
  ```json
  true
  ```

- `twenty_four_hour_time` (optional)
  Type: boolean
  
  Whether time should be [displayed in 24-hour notation](/help/change-the-time-format).
  
  **Changes**: New in Zulip 5.0 (feature level 99).
  Previously, this default was edited using the
  `default_twenty_four_hour_time` parameter to the `PATCH /realm` endpoint.
  
  
  Example:
  
  ```json
  true
  ```

- `send_private_typing_notifications` (optional)
  Type: boolean
  
  Whether [typing notifications](/help/typing-notifications) be sent when composing
  direct messages.
  
  **Changes**: New in Zulip 5.0 (feature level 105).
  
  
  Example:
  
  ```json
  true
  ```

- `send_stream_typing_notifications` (optional)
  Type: boolean
  
  Whether [typing notifications](/help/typing-notifications) be sent when composing
  channel messages.
  
  **Changes**: New in Zulip 5.0 (feature level 105).
  
  
  Example:
  
  ```json
  true
  ```

- `send_read_receipts` (optional)
  Type: boolean
  
  Whether other users are allowed to see whether you've
  read messages.
  
  **Changes**: New in Zulip 5.0 (feature level 105).
  
  
  Example:
  
  ```json
  true
  ```

- `email_address_visibility` (optional)
  Type: integer
  
  The [policy][permission-level] for [which other users][help-email-visibility]
  in this organization can see the user's real email address.
  
  - 1 = Everyone
  - 2 = Members only
  - 3 = Administrators only
  - 4 = Nobody
  - 5 = Moderators only
  
  **Changes**: New in Zulip 7.0 (feature level 163), replacing the
  realm-level setting.
  
  [permission-level]: /api/roles-and-permissions#permission-levels
  [help-email-visibility]: /help/configure-email-visibility
  
  
  enum: [1,2,3,4,5]
  
  Example:
  
  ```json
  1
  ```

- `web_navigate_to_sent_message` (optional)
  Type: boolean
  
  Web/desktop app setting for whether the user's view should
  automatically go to the conversation where they sent a message.
  
  **Changes**: New in Zulip 9.0 (feature level 268). Previously,
  this behavior was not configurable.
  
  
  Example:
  
  ```json
  true
  ```

- `web_right_click_opens_message_actions_menu` (optional)
  Type: boolean
  
  Web/desktop app setting for whether right-clicking on a message
  opens the message actions menu instead of the browser's context menu.
  
  **Changes**: New in Zulip 14.0 (feature level 526).
  
  
  Example:
  
  ```json
  false
  ```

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
curl -X PATCH 'https://example.zulipchat.com/api/v1/realm/user_settings_defaults' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'starred_message_counts=true&receives_typing_notifications=true&web_suggest_update_timezone=true&fluid_layout_width=true&high_contrast_mode=true&web_mark_read_on_scroll_policy=1&web_channel_default_view=1&web_font_size_px=14&web_line_height_percent=122&color_scheme=1&enable_drafts_synchronization=true&translate_emoticons=true&display_emoji_reaction_users=false&web_home_view=all_messages&web_escape_navigates_to_home_view=true&left_side_userlist=true&emojiset=google&demote_inactive_streams=1&user_list_style=1&web_animate_image_previews=on_hover&web_stream_unreads_count_display_policy=2&hide_ai_features=true&web_inbox_show_channel_folders=true&web_left_sidebar_topics_order=1&web_left_sidebar_show_channel_folders=true&web_left_sidebar_unreads_count_summary=true&enable_stream_desktop_notifications=true&enable_stream_email_notifications=true&enable_stream_push_notifications=true&enable_stream_audible_notifications=true&notification_sound=ding&enable_desktop_notifications=true&enable_sounds=true&enable_followed_topic_desktop_notifications=true&enable_followed_topic_email_notifications=true&enable_followed_topic_push_notifications=false&enable_followed_topic_audible_notifications=false&email_notifications_batching_period_seconds=120&enable_offline_email_notifications=true&enable_offline_push_notifications=true&enable_online_push_notifications=true&enable_digest_emails=true&message_content_in_email_notifications=true&pm_content_in_desktop_notifications=true&wildcard_mentions_notify=true&enable_followed_topic_wildcard_mentions_notify=true&desktop_icon_count_display=1&realm_name_in_email_notifications_policy=1&automatically_follow_topics_policy=1&automatically_unmute_topics_in_muted_streams_policy=1&automatically_follow_topics_where_mentioned=true&resolved_topic_notice_auto_read_policy=except_followed&presence_enabled=true&enter_sends=true&twenty_four_hour_time=true&send_private_typing_notifications=true&send_stream_typing_notifications=true&send_read_receipts=true&email_address_visibility=1&web_navigate_to_sent_message=true&web_right_click_opens_message_actions_menu=false'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/user_settings_defaults', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'starred_message_counts=true&receives_typing_notifications=true&web_suggest_update_timezone=true&fluid_layout_width=true&high_contrast_mode=true&web_mark_read_on_scroll_policy=1&web_channel_default_view=1&web_font_size_px=14&web_line_height_percent=122&color_scheme=1&enable_drafts_synchronization=true&translate_emoticons=true&display_emoji_reaction_users=false&web_home_view=all_messages&web_escape_navigates_to_home_view=true&left_side_userlist=true&emojiset=google&demote_inactive_streams=1&user_list_style=1&web_animate_image_previews=on_hover&web_stream_unreads_count_display_policy=2&hide_ai_features=true&web_inbox_show_channel_folders=true&web_left_sidebar_topics_order=1&web_left_sidebar_show_channel_folders=true&web_left_sidebar_unreads_count_summary=true&enable_stream_desktop_notifications=true&enable_stream_email_notifications=true&enable_stream_push_notifications=true&enable_stream_audible_notifications=true&notification_sound=ding&enable_desktop_notifications=true&enable_sounds=true&enable_followed_topic_desktop_notifications=true&enable_followed_topic_email_notifications=true&enable_followed_topic_push_notifications=false&enable_followed_topic_audible_notifications=false&email_notifications_batching_period_seconds=120&enable_offline_email_notifications=true&enable_offline_push_notifications=true&enable_online_push_notifications=true&enable_digest_emails=true&message_content_in_email_notifications=true&pm_content_in_desktop_notifications=true&wildcard_mentions_notify=true&enable_followed_topic_wildcard_mentions_notify=true&desktop_icon_count_display=1&realm_name_in_email_notifications_policy=1&automatically_follow_topics_policy=1&automatically_unmute_topics_in_muted_streams_policy=1&automatically_follow_topics_where_mentioned=true&resolved_topic_notice_auto_read_policy=except_followed&presence_enabled=true&enter_sends=true&twenty_four_hour_time=true&send_private_typing_notifications=true&send_stream_typing_notifications=true&send_read_receipts=true&email_address_visibility=1&web_navigate_to_sent_message=true&web_right_click_opens_message_actions_menu=false',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/realm/user_settings_defaults',
    data='starred_message_counts=true&receives_typing_notifications=true&web_suggest_update_timezone=true&fluid_layout_width=true&high_contrast_mode=true&web_mark_read_on_scroll_policy=1&web_channel_default_view=1&web_font_size_px=14&web_line_height_percent=122&color_scheme=1&enable_drafts_synchronization=true&translate_emoticons=true&display_emoji_reaction_users=false&web_home_view=all_messages&web_escape_navigates_to_home_view=true&left_side_userlist=true&emojiset=google&demote_inactive_streams=1&user_list_style=1&web_animate_image_previews=on_hover&web_stream_unreads_count_display_policy=2&hide_ai_features=true&web_inbox_show_channel_folders=true&web_left_sidebar_topics_order=1&web_left_sidebar_show_channel_folders=true&web_left_sidebar_unreads_count_summary=true&enable_stream_desktop_notifications=true&enable_stream_email_notifications=true&enable_stream_push_notifications=true&enable_stream_audible_notifications=true&notification_sound=ding&enable_desktop_notifications=true&enable_sounds=true&enable_followed_topic_desktop_notifications=true&enable_followed_topic_email_notifications=true&enable_followed_topic_push_notifications=false&enable_followed_topic_audible_notifications=false&email_notifications_batching_period_seconds=120&enable_offline_email_notifications=true&enable_offline_push_notifications=true&enable_online_push_notifications=true&enable_digest_emails=true&message_content_in_email_notifications=true&pm_content_in_desktop_notifications=true&wildcard_mentions_notify=true&enable_followed_topic_wildcard_mentions_notify=true&desktop_icon_count_display=1&realm_name_in_email_notifications_policy=1&automatically_follow_topics_policy=1&automatically_unmute_topics_in_muted_streams_policy=1&automatically_follow_topics_where_mentioned=true&resolved_topic_notice_auto_read_policy=except_followed&presence_enabled=true&enter_sends=true&twenty_four_hour_time=true&send_private_typing_notifications=true&send_stream_typing_notifications=true&send_read_receipts=true&email_address_visibility=1&web_navigate_to_sent_message=true&web_right_click_opens_message_actions_menu=false'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
