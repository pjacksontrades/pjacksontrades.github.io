# Register an event queue

`POST /register`

This powerful endpoint can be used to register a Zulip "event queue"
(subscribed to certain types of "events", or updates to the messages
and other Zulip data the current user has access to), as well as to
fetch the current state of that data.

(`register` also powers the `call_on_each_event` Python API, and is
intended primarily for complex applications for which the more convenient
`call_on_each_event` API is insufficient).

This endpoint returns a `queue_id` and a `last_event_id`; these can be
used in subsequent calls to the
["events" endpoint](/api/get-events) to request events from
the Zulip server using long-polling.

The server will queue events for up to `idle_queue_timeout_secs`
seconds of inactivity. After that timeout, your event queue will be
garbage-collected. The server will send `heartbeat` events
every minute, which makes it easy to implement a robust client that
does not miss events unless the client loses network connectivity
with the Zulip server for longer than the configured timeout.

Once the server garbage-collects your event queue, the server will
[return an error](/api/get-events#bad_event_queue_id-errors)
with a code of `BAD_EVENT_QUEUE_ID` if you try to fetch events from
the event queue. Your software will need to handle that error
condition by re-initializing itself (e.g. this is what triggers your
browser reloading the Zulip web app when your laptop comes back online
after being offline for more than `idle_queue_timeout_secs` seconds).

When prototyping with this API, we recommend first calling `register`
with no `event_types` parameter to see all the available data from all
supported event types. Before using your client in production, you
should set appropriate `event_types` and `fetch_event_types` filters
so that your client only requests the data it needs. A few minutes
doing this often saves 90% of the total bandwidth and other resources
consumed by a client using this API.

See the [events system developer documentation][events-system-docs]
if you need deeper details about how the Zulip event queue system
works, avoids clients needing to worry about large classes of
potentially messy races, etc.

**Changes**: New in Zulip 12.0 (feature level 481),
the `idle_queue_timeout` request parameter and `idle_queue_timeout_secs`
response field were added to allow clients to configure
how long the server keeps an event queue alive during inactivity.

Removed `dense_mode` setting in Zulip 10.0 (feature level 364)
as we now have `web_font_size_px` and `web_line_height_percent`
settings for more control.

Before Zulip 7.0 (feature level 183), the
`realm_community_topic_editing_limit_seconds` property
was returned by the response. It was removed because it
had not been in use since the realm setting
`move_messages_within_stream_limit_seconds` was introduced
in feature level 162.

In Zulip 7.0 (feature level 163), the realm setting
`email_address_visibility` was removed. It was replaced by a [user
setting](/api/update-settings#parameter-email_address_visibility) with
a [realm user default][user-defaults], with the encoding of different
values preserved. Clients can support all versions by supporting the
current API and treating every user as having the realm's
`email_address_visibility` value.

[user-defaults]: /api/update-realm-user-settings-defaults#parameter-email_address_visibility
[events-system-docs]: https://zulip.readthedocs.io/en/latest/subsystems/events-system.html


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

- `apply_markdown` (optional)
  Type: boolean
  
  Set to `true` if you would like the content to be rendered in HTML
  format (otherwise the API will return the raw text that the user
  entered)
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `client_gravatar` (optional)
  Type: boolean
  
  Whether the client supports computing gravatars URLs. If
  enabled, `avatar_url` will be included in the response only
  if there is a Zulip avatar, and will be `null` for users who
  are using gravatar as their avatar. This option
  significantly reduces the compressed size of user data,
  since gravatar URLs are long, random strings and thus do not
  compress well. The `client_gravatar` field is set to `true` if
  clients can compute their own gravatars.
  
  The default value is `true` for authenticated requests and
  `false` for [unauthenticated
  requests](/help/public-access-option). Passing `true` in
  an unauthenticated request is an error.
  
  **Changes**: Before Zulip 6.0 (feature level 149), this
  parameter was silently ignored and processed as though it
  were `false` in unauthenticated requests.
  
  
  Example:
  
  ```json
  false
  ```

- `include_subscribers` (optional)
  Type: string
  
  Whether each returned channel object should include a `subscribers`
  field containing a list of the user IDs of its subscribers.
  
  Client apps supporting organizations with many thousands of users
  should not pass `true`, because the full subscriber matrix may be
  several megabytes of data. The `partial` value, combined with the
  `subscriber_count` and fetching subscribers for individual channels as
  needed, is recommended to support client app features where channel
  subscriber data is useful.
  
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
  
  Passing `true` in an [unauthenticated
  request](/help/public-access-option) is an error.
  
  **Changes**: The `partial` value is new in Zulip 11.0 (feature level 412).
  
  Before Zulip 6.0 (feature level 149), this parameter was silently
  ignored and processed as though it were `false` in unauthenticated
  requests.
  
  New in Zulip 2.1.0.
  
  
  default: "false"
  
  enum: ["true","false","partial"]
  
  Example:
  
  ```json
  "true"
  ```

- `slim_presence` (optional)
  Type: boolean
  
  If `true`, the `presences` object returned in the response will be keyed
  by user ID and the entry for each user's presence data will be in the
  modern format.
  
  **Changes**: New in Zulip 3.0 (no feature level; API unstable).
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `presence_history_limit_days` (optional)
  Type: integer
  
  Limits how far back in time to fetch user presence data. If not specified,
  defaults to 14 days. A value of N means that the oldest presence data
  fetched will be from at most N days ago.
  
  **Changes**: New in Zulip 10.0 (feature level 288).
  
  
  Example:
  
  ```json
  365
  ```

- `event_types` (optional)
  Reference: [Event_types](/api/models/event-types.md); Type: Array<string>
  
  A JSON-encoded array indicating which types of events you're interested
  in. Values that you might find useful include:
  
  - **message** (messages)
  - **subscription** (changes in your subscriptions)
  - **realm_user** (changes to users in the organization and
    their properties, such as their name).
  
  If you do not specify this parameter, you will receive all
  events, and have to filter out the events not relevant to
  your client in your client code. For most applications, one
  is only interested in messages, so one specifies:
  `"event_types": ["message"]`
  
  Event types not supported by the server are ignored, in order to simplify
  the implementation of client apps that support multiple server versions.
  
  
  Example:
  
  ```json
  [
    "message"
  ]
  ```

- `all_public_streams` (optional)
  Reference: [AllPublicChannels](/api/models/allpublicchannels.md); Type: AllPublicChannels
  
  Whether you would like to request message events from all public
  channels. Useful for workflow bots that you'd like to see all new messages
  sent to public channels. (You can also subscribe the user to private channels).
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `client_capabilities` (optional)
  Type: object
  
  Dictionary containing details on features the client supports that are
  relevant to the format of responses sent by the server.
  
  - `notification_settings_null`: Boolean for whether the
    client can handle the current API with `null` values for
    channel-level notification settings (which means the channel
    is not customized and should inherit the user's global
    notification settings for channel messages).
    <br />
    **Changes**: New in Zulip 2.1.0. In earlier Zulip releases,
    channel-level notification settings were simple booleans.
  
  - `bulk_message_deletion`: Boolean for whether the client's
    handler for the `delete_message` event type has been
    updated to process the new bulk format (with a
    `message_ids`, rather than a singleton `message_id`).
    Otherwise, the server will send `delete_message` events
    in a loop.
    <br />
    **Changes**: New in Zulip 3.0 (feature level 13). This
    capability is for backwards-compatibility; it will be
    required in a future server release.
  
  - `user_avatar_url_field_optional`: Boolean for whether the
    client required avatar URLs for all users, or supports
    using `GET /avatar/{user_id}` to access user avatars. If the
    client has this capability, the server may skip sending a
    `avatar_url` field in the `realm_user` at its sole discretion
    to optimize network performance. This is an important optimization
    in organizations with 10,000s of users.
    <br />
    **Changes**: New in Zulip 3.0 (feature level 18).
  
  - `stream_typing_notifications`: Boolean for whether the client
    supports channel typing notifications.
    <br />
    **Changes**: New in Zulip 4.0 (feature level 58). This capability is
    for backwards-compatibility; it will be required in a
    future server release.
  
  - `user_settings_object`: Has no effect with modern servers. Previously,
    this was a boolean for whether the client supported the modern
    [`user_settings` event type](/api/get-events#user_settings-update) and
    the top-level `user_settings` object in this endpoint's response.
    <br />
    **Changes**: Prior to Zulip 12.0 (feature level 439), if false, the
    server would additionally send the legacy `update_global_notifications`
    and `update_display_settings` event types, if requested.
    <br />
    New in Zulip 5.0 (feature level 89). Because the feature level 89 API
    changes were merged together, clients could safely make a request with
    this client capability, and also request all three event types
    (`user_settings`, `update_display_settings`, and
    `update_global_notifications`), and then use the `zulip_feature_level`
    in this endpoint's response or the presence/absence of a `user_settings`
    key to determine where to look for the data.
  
  - `linkifier_url_template`: Boolean for whether the client accepts
    [linkifiers][help-linkifiers] that use [RFC 6570][rfc6570] compliant
    URL templates for linkifying matches. If false or unset, then the
    `realm_linkifiers` array in the `/register` response will be empty
    if present, and no `realm_linkifiers` [events][events-linkifiers]
    will be sent to the client.
    <br />
    **Changes**: New in Zulip 7.0 (feature level 176). This capability
    is for backwards-compatibility.
  
  - `user_list_incomplete`: Boolean for whether the client supports not having an
    incomplete user database. If true, then the `realm_users` array in the `register`
    response will not include data for inaccessible users and clients of guest users will
    not receive `realm_user op:add` events for newly created users that are not accessible
    to the current user.
    <br />
    **Changes**: New in Zulip 8.0 (feature level 232). This
    capability is for backwards-compatibility.
  
  - `include_deactivated_groups`: Boolean for whether the client can handle
    deactivated user groups by themselves. If false, then the `realm_user_groups`
    array in the `/register` response will only include active groups, and clients
    will receive a `remove` event instead of an `update` event when a group is
    deactivated, and an `add` event instead of an `update` event when a group is
    reactivated. Additionally, when a deactivated user group is renamed, no
    `update` event is sent to the client. Other `update` events for a
    deactivated group, such as changes to its description and permission
    settings, are still sent.
    <br />
    **Changes**: New in Zulip 10.0 (feature level 294). This
    capability is for backwards-compatibility.
  
  - `archived_channels`: Boolean for whether the client supports processing
    [archived channels](/help/archive-a-channel) in the `stream` and
    `subscription` event types. If `false`, the server will not include data
    related to archived channels in the `register` response or in events.
    <br />
    **Changes**: New in Zulip 10.0 (feature level 315). This allows clients to
    access archived channels, without breaking backwards-compatibility for
    existing clients.
  
  - `empty_topic_name`: Boolean for whether the client supports processing
    the empty string as a topic name. Clients not declaring this capability
    will be sent the value of `realm_empty_topic_display_name` found in the
    [POST /register](/api/register-queue) response instead of the empty string
    wherever topic names appear in the register response or events involving
    topic names.
    <br/>
    **Changes**: New in Zulip 10.0 (feature level 334). Previously,
    the empty string was not a valid topic name.
  
  - `simplified_presence_events`: Boolean for whether the client supports
    receiving the [`presence` event type](/api/get-events#presence) with
    user presence data in the modern format. If true, the server will
    send these events with the `presences` field that has the user presence
    data in the modern format. Otherwise, these event will contain fields
    with legacy format user presence data.
    <br />
    **Changes**: New in Zulip 11.0 (feature level 419).
  
  - `individual_emoji_changes`: Boolean for whether the client supports
    receiving the [`realm_emoji/add` and `realm_emoji/edit` event
    types](/api/get-events#realm_emoji-add). If true, the server will
    send individual `realm_emoji/add` events when a custom emoji is
    added, and `realm_emoji/edit` events when a custom emoji's
    properties are changed (e.g., deactivated). Otherwise, the server
    will send the legacy `realm_emoji/update` event containing all
    custom emoji for the organization.
    <br />
    **Changes**: New in Zulip 12.0 (feature level 491).
  
  [help-linkifiers]: /help/add-a-custom-linkifier
  [rfc6570]: https://www.rfc-editor.org/rfc/rfc6570.html
  [events-linkifiers]: /api/get-events#realm_linkifiers
  
  
  Example:
  
  ```json
  {
    "notification_settings_null": true
  }
  ```

- `fetch_event_types` (optional)
  Type: Array<string>
  
  Same as the `event_types` parameter except that the values in
  `fetch_event_types` are used to fetch initial data. If
  `fetch_event_types` is not provided, `event_types` is used and if
  `event_types` is not provided, this parameter defaults to `null`.
  
  Event types not supported by the server are ignored, in order to simplify
  the implementation of client apps that support multiple server versions.
  
  
  Example:
  
  ```json
  [
    "message"
  ]
  ```
  
  Items:
    Type: string

- `narrow` (optional)
  Reference: [Narrow](/api/models/narrow.md); Type: Array<Array<string>>
  
  A JSON-encoded array of arrays of length 2 indicating the
  [narrow filter(s)](/api/construct-narrow) for which you'd
  like to receive events for.
  
  For example, to receive events for direct messages (including
  group direct messages) received by the user, one can use
  `"narrow": [["is", "dm"]]`.
  
  Unlike the API for [fetching messages](/api/get-messages),
  this narrow parameter is simply a filter on messages that the
  user receives through their channel subscriptions (or because
  they are a recipient of a direct message).
  
  This means that a client that requests a `narrow` filter of
  `[["channel", "Denmark"]]` will receive events for new messages
  sent to that channel while the user is subscribed to that
  channel. The client will not receive any message events at all
  if the user is not subscribed to `"Denmark"`.
  
  Newly created bot users are not usually subscribed to any
  channels, so bots using this API need to be
  [subscribed](/api/subscribe) to any channels whose messages
  you'd like them to process using this endpoint.
  
  See the `all_public_streams` parameter for how to process all
  public channel messages in an organization.
  
  **Changes**: See [changes section](/api/construct-narrow#changes)
  of search/narrow filter documentation.
  
  
  default: []
  
  Example:
  
  ```json
  [
    [
      "channel",
      "Denmark"
    ]
  ]
  ```

- `idle_queue_timeout` (optional)
  Type: integer | string
  
  At least how long (in seconds) the server should keep the event
  queue alive when the client is not polling. If the client does
  not poll before this timeout, the queue will eventually be
  garbage-collected.
  
  Alternatively, the string `"mobile"` can be passed to use the
  server's recommended timeout for mobile clients. This is
  currently 12 hours, but may change in the future.
  
  If not specified, the server uses a default of 10 minutes. The
  maximum allowed value is 7 days.
  
  **Changes**: New in Zulip 12.0 (feature level 481).
  
  
  Example:
  
  ```json
  3600
  ```
  
  oneOf:
    Type: integer
    
    minimum: 1
  
    Type: string
    
    enum: ["mobile"]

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
    "last_event_id": -1,
    "msg": "",
    "queue_id": "fb67bf8a-c031-47cc-84cf-ed80accacda8",
    "idle_queue_timeout_secs": 600,
    "realm_emoji": {
      "1": {
        "author_id": 5,
        "deactivated": false,
        "id": "1",
        "name": "green_tick",
        "source_url": "/user_avatars/1/emoji/images/1.png"
      },
      "2": {
        "author_id": 3,
        "deactivated": false,
        "id": "2",
        "name": "animated_img",
        "source_url": "/user_avatars/1/emoji/images/animated_img.gif",
        "still_url": "/user_avatars/1/emoji/images/still/animated_img.png"
      }
    },
    "result": "success",
    "zulip_feature_level": 2,
    "zulip_version": "5.0-dev-1650-gc3fd37755f",
    "zulip_merge_base": "5.0-dev-1646-gea6b21cd8c"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `queue_id` (optional)
    Type: string; nullable
    
    The ID of the queue that has been allocated for your client.
    
    Will be `null` only for unauthenticated access in realms that have
    enabled the [public access option](/help/public-access-option).
    
  
  - `idle_queue_timeout_secs` (optional)
    Type: integer
    
    The effective idle queue timeout for the allocated queue,
    in seconds. This is the resolved value of the
    `idle_queue_timeout` request parameter, after applying
    defaults and server-side limits.
    
    Not present for unauthenticated access in realms that have
    enabled the [public access option](/help/public-access-option).
    
    **Changes**: New in Zulip 12.0 (feature level 481).
    
  
  - `last_event_id` (optional)
    Type: integer
    
    The initial value of `last_event_id` to pass to `GET /api/v1/events`.
    
  
  - `zulip_feature_level` (optional)
    Type: integer
    
    The server's current [Zulip feature level](/api/changelog).
    
    **Changes**: As of Zulip 3.0 (feature level 3), this is always present
    in the endpoint's response. Previously, it was only present if
    `event_types` included `zulip_version`.
    
    New in Zulip 3.0 (feature level 1).
    
  
  - `zulip_version` (optional)
    Type: string
    
    The server's version number. This is often a release version number,
    like `2.1.7`. But for a server running a [version from Git][git-release],
    it will be a Git reference to the commit, like `5.0-dev-1650-gc3fd37755f`.
    
    **Changes**: As of Zulip 3.0 (feature level 3), this is always present
    in the endpoint's response. Previously, it was only present if
    `event_types` included `zulip_version`.
    
    [git-release]: https://zulip.readthedocs.io/en/latest/overview/release-lifecycle.html#git-versions
    
  
  - `zulip_merge_base` (optional)
    Type: string
    
    The `git merge-base` between `zulip_version` and official branches
    in the public
    [Zulip server and web app repository](https://github.com/zulip/zulip),
    in the same format as `zulip_version`. This will equal
    `zulip_version` if the server is not running a fork of the Zulip server.
    
    This will be `""` if the server does not know its `merge-base`.
    
    **Changes**: New in Zulip 5.0 (feature level 88).
    
  
  - `alert_words` (optional)
    Type: Array<string>
    
    Present if `alert_words` is present in `fetch_event_types`.
    
    An array of strings, each an [alert word](/help/dm-mention-alert-notifications#alert-words)
    that the current user has configured.
    
    
    Items:
      Type: string
  
  - `custom_profile_fields` (optional)
    Type: Array<CustomProfileField>
    
    Present if `custom_profile_fields` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary contains the
    details of a single custom profile field that is available to users
    in this Zulip organization. This must be combined with the custom profile
    field values on individual user objects to display users' profiles.
    
    
    Items:
      Reference: [CustomProfileField](/api/models/customprofilefield.md); Type: CustomProfileField
      
      Dictionary containing the details of a custom profile field configured
      for this organization.
      
  
  - `custom_profile_field_types` (optional)
    Type: object
    
    Present if `custom_profile_fields` is present in `fetch_event_types`.
    
    An array of objects; each object describes a type of custom profile field
    that could be configured on this Zulip server. Each custom profile type
    has an ID and the `type` property of a custom profile field is equal
    to one of these IDs.
    
    This attribute is only useful for clients containing UI for changing
    the set of configured custom profile fields in a Zulip organization.
    
    
    Additional properties: 
      Type: object
      
      `{FIELD_TYPE}`: Dictionary which contains the details
      of the field type with the field type as the name of the
      property itself. The current supported field types are as follows:
      
      - `SHORT_TEXT`
      - `PARAGRAPH`
      - `DATE` for date-based fields.
      - `DROPDOWN` for a list of options.
      - `URL` for links.
      - `EXTERNAL_ACCOUNT` for external accounts.
      - `USER` for selecting a user for the field.
      - `PRONOUNS` for a short text field with convenient typeahead for one's preferred pronouns.
      
      **Changes**: `PRONOUNS` type added in Zulip 6.0 (feature level 151).
      
      
      - `id` (optional)
        Type: integer
        
        The ID of the custom profile field type.
        
      
      - `name` (optional)
        Type: string
        
        The name of the custom profile field type.
        
      
      Additional properties: false
  
  - `realm_date_created` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The UNIX timestamp (UTC) for when the organization was
    created.
    
    **Changes**: New in Zulip 8.0 (feature level 203).
    
  
  - `demo_organization_scheduled_deletion_date` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`,
    and the realm is a demo organization.
    
    The UNIX timestamp (UTC) when the demo organization will be
    automatically deleted. Clients should use this to display a
    prominent warning to the user that the organization will be
    deleted at the indicated time.
    
    **Changes**: New in Zulip 5.0 (feature level 94).
    
  
  - `drafts` (optional)
    Type: Array<Draft>
    
    An array containing draft objects for the user. These drafts are being
    stored on the backend for the purpose of syncing across devices. This
    array will be empty if `enable_drafts_synchronization` is set to `false`.
    
    
    Items:
      Reference: [Draft](/api/models/draft.md); Type: Draft
      
      A dictionary for representing a message draft.
      
  
  - `onboarding_steps` (optional)
    Type: Array<OnboardingStep>
    
    Present if `onboarding_steps` is present in `fetch_event_types`.
    
    An array of dictionaries, where each dictionary contains details about
    a single onboarding step that should be shown to the user.
    
    We expect that only official Zulip clients will interact with this data.
    
    **Changes**: Before Zulip 8.0 (feature level 233), this array was named
    `hotspots`. Prior to this feature level, one-time notice onboarding
    steps were not supported, and the `type` field in these objects did not
    exist as all onboarding steps were implicitly hotspots.
    
    
    Items:
      Reference: [OnboardingStep](/api/models/onboardingstep.md); Type: OnboardingStep
      
      Dictionary containing details of a single onboarding step.
      
  
  - `navigation_tour_video_url` (optional)
    Type: string; nullable
    
    Present if `onboarding_steps` is present in `fetch_event_types`.
    
    URL of the navigation tour video to display to new users during
    onboarding. If `null`, the onboarding video experience is disabled.
    
    **Changes**: New in Zulip 10.0 (feature level 369).
    
  
  - `max_message_id` (optional)
    Type: integer
    
    Present if `message` is present in `fetch_event_types`.
    
    The highest message ID among all messages the user has received as of the
    moment of this request.
    
    **Deprecated**: This field may be removed in future versions as it no
    longer has a clear purpose. Clients wishing to fetch the latest messages
    should pass `"anchor": "latest"` to `GET /messages`.
    
    
    deprecated: true
  
  - `max_reminder_note_length` (optional)
    Type: integer
    
    The maximum allowed length for a reminder note, in Unicode code points.
    
    **Changes**: New in Zulip 11.0 (feature level 415).
    
  
  - `max_stream_name_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum allowed length for a channel name, in Unicode code
    points. Clients should use this property rather than hardcoding
    field sizes.
    
    **Changes**: New in Zulip 4.0 (feature level 53). Previously,
    this required `stream` in `fetch_event_types`, was called
    `stream_name_max_length`, and always had a value of 60.
    
  
  - `max_stream_description_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum allowed length for a channel description, in Unicode
    code points. Clients should use this property rather than hardcoding
    field sizes.
    
    **Changes**: New in Zulip 4.0 (feature level 53). Previously,
    this required `stream` in `fetch_event_types`, was called
    `stream_description_max_length`, and always had a value of 1024.
    
  
  - `max_channel_folder_name_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum allowed length for a channel folder name, in Unicode
    code points. Clients should use this property rather than hardcoding
    field sizes.
    
    **Changes**: New in Zulip 11.0 (feature level 410). Clients should use
    60 as a fallback value on previous feature levels.
    
  
  - `max_channel_folder_description_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum allowed length for a channel folder description, in
    Unicode code points. Clients should use this property rather than
    hardcoding field sizes.
    
    **Changes**: New in Zulip 11.0 (feature level 410). Clients should use
    1024 as a fallback value on previous feature levels.
    
  
  - `max_topic_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum allowed length for a topic, in Unicode code points.
    Clients should use this property rather than hardcoding field
    sizes.
    
    **Changes**: New in Zulip 4.0 (feature level 53). Previously,
    this property always had a value of 60.
    
  
  - `max_message_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum allowed length for a message, in Unicode code points.
    Clients should use this property rather than hardcoding field
    sizes.
    
    **Changes**: New in Zulip 4.0 (feature level 53). Previously,
    this property always had a value of 10000.
    
  
  - `server_min_deactivated_realm_deletion_days` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    The minimum permitted number of days before full data deletion
    (users, channels, messages, etc.) of a deactivated organization.
    If `null`, then a deactivated organization's data can be
    deleted immediately.
    
    **Changes**: New in Zulip 10.0 (feature level 332)
    
  
  - `server_max_deactivated_realm_deletion_days` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum permitted number of days before full data deletion
    (users, channels, messages, etc.) of a deactivated organization.
    If `null`, then a deactivated organization's data can be
    retained indefinitely.
    
    **Changes**: New in Zulip 10.0 (feature level 332).
    
  
  - `server_presence_ping_interval_seconds` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    For clients implementing the [presence](/api/get-presence) system,
    the time interval the client should use for sending presence requests
    to the server (and thus receive presence updates from the server).
    
    It is important for presence implementations to use both this and
    `server_presence_offline_threshold_seconds` correctly, so that a Zulip
    server can change these values to manage the trade-off between load and
    freshness of presence data.
    
    **Changes**: New in Zulip 7.0 (feature level 164). Clients should use 60
    for older Zulip servers, since that's the value that was hardcoded in the
    Zulip mobile apps prior to this parameter being introduced.
    
  
  - `server_presence_offline_threshold_seconds` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    How old a presence timestamp for a given user can be before the user
    should be displayed as offline by clients displaying Zulip presence
    data. See the related `server_presence_ping_interval_seconds` for details.
    
    **Changes**: New in Zulip 7.0 (feature level 164). Clients should use 140
    for older Zulip servers, since that's the value that was hardcoded in the
    Zulip client apps prior to this parameter being introduced.
    
  
  - `server_typing_started_expiry_period_milliseconds` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    For clients implementing [typing notifications](/api/set-typing-status)
    protocol, the time interval in milliseconds that the client should wait
    for additional [typing start](/api/get-events#typing-start) events from
    the server before removing an active typing indicator.
    
    **Changes**: New in Zulip 8.0 (feature level 204). Clients should use 15000
    for older Zulip servers, since that's the value that was hardcoded in the
    Zulip apps prior to this parameter being introduced.
    
  
  - `server_typing_stopped_wait_period_milliseconds` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    For clients implementing [typing notifications](/api/set-typing-status)
    protocol, the time interval in milliseconds that the client should wait
    when a user stops interacting with the compose UI before sending a stop
    notification to the server.
    
    **Changes**: New in Zulip 8.0 (feature level 204). Clients should use 5000
    for older Zulip servers, since that's the value that was hardcoded in the
    Zulip apps prior to this parameter being introduced.
    
  
  - `server_typing_started_wait_period_milliseconds` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    For clients implementing [typing notifications](/api/set-typing-status)
    protocol, the time interval in milliseconds that the client should use
    to send regular start notifications to the server to indicate that the
    user is still actively interacting with the compose UI.
    
    **Changes**: New in Zulip 8.0 (feature level 204). Clients should use 10000
    for older Zulip servers, since that's the value that was hardcoded in the
    Zulip apps prior to this parameter being introduced.
    
  
  - `scheduled_messages` (optional)
    Type: Array<ScheduledMessage>
    
    Present if `scheduled_messages` is present in `fetch_event_types`.
    
    An array of all undelivered scheduled messages by the user.
    
    **Changes**: New in Zulip 7.0 (feature level 179).
    
    
    Items:
      Reference: [ScheduledMessage](/api/models/scheduledmessage.md); Type: ScheduledMessageBase & any
  
  - `reminders` (optional)
    Type: Array<Reminder>
    
    Present if `reminders` is present in `fetch_event_types`.
    
    An array of all undelivered reminders scheduled by the user.
    
    **Changes**: New in Zulip 11.0 (feature level 399).
    
    
    Items:
      Reference: [Reminder](/api/models/reminder.md); Type: Reminder
      
      Object containing details of the scheduled message.
      
  
  - `muted_topics` (optional)
    Type: Array<Array<string | integer>>
    
    Present if `muted_topics` is present in `fetch_event_types`.
    
    Array of tuples, where each tuple describes a muted topic.
    The first element of the tuple is the channel name in which the topic
    has to be muted, the second element is the topic name to be muted
    and the third element is an integer UNIX timestamp representing
    when the topic was muted.
    
    **Changes**: Deprecated in Zulip 6.0 (feature level 134). Starting
    with this version, `muted_topics` will only be present in the
    response if the `user_topic` object, which generalizes and replaces
    this field, is not explicitly requested via `fetch_event_types`.
    
    Before Zulip 3.0 (feature level 1), the `muted_topics`
    array objects were 2-item tuples and did not include the timestamp
    information for when the topic was muted.
    
    
    deprecated: true
    
    Items:
      Type: Array<string | integer>
      
      Items:
        Type: string | integer
        
        oneOf:
          Type: string
        
          Type: integer
  
  - `muted_users` (optional)
    Type: Array<object>
    
    Present if `muted_users` is present in `fetch_event_types`.
    
    A list of dictionaries where each dictionary describes
    a [muted user](/api/mute-user).
    
    **Changes**: New in Zulip 4.0 (feature level 48).
    
    
    Items:
      Type: object
      
      Object containing the user ID and timestamp of a muted user.
      
      
      - `id` (optional)
        Type: integer
        
        The ID of the muted user.
        
      
      - `timestamp` (optional)
        Type: integer
        
        An integer UNIX timestamp representing when the user was muted.
        
      
      Additional properties: false
  
  - `presences` (optional)
    Type: object
    
    Present if `presence` is present in `fetch_event_types`.
    
    A dictionary where each entry describes the presence details of a
    user in the Zulip organization.
    
    The format of the entry (modern or legacy) depends on the value of
    [`slim_presence`](#parameter-slim_presence).
    
    Users who have been offline for multiple weeks may not appear in this object.
    
    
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
          
  
  - `presence_last_update_id` (optional)
    Type: integer
    
    Present if `presence` is present in `fetch_event_types`.
    
    Provides the `last_update_id` value of the latest presence data fetched by
    the server and included in the response in `presences`. This can be used
    as the value of the `presence_last_update_id` parameter when polling
    for presence data at the [/users/me/presence](/api/update-presence) endpoint
    to tell the server to only fetch the relevant newer data in order to skip
    redundant already-known presence information.
    
    **Changes**: New in Zulip 9.0 (feature level 263).
    
  
  - `server_timestamp` (optional)
    Type: number
    
    Present if `presence` is present in `fetch_event_types`.
    
    The time when the server fetched the
    `presences` data included in the response.
    Matches the similar field in presence
    responses.
    
    **Changes**: New in Zulip 5.0 (feature level 70).
    
  
  - `realm_domains` (optional)
    Type: Array<RealmDomain>
    
    Present if `realm_domains` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary describes an allowed domain
    for [user account email addresses](/help/restrict-account-creation).
    
    
    Items:
      Reference: [RealmDomain](/api/models/realmdomain.md); Type: RealmDomain
  
  - `realm_emoji` (optional)
    Type: object
    
    Present if `realm_emoji` is present in `fetch_event_types`.
    
    An object in which keys are RealmEmoji ids, and the
    values describe the custom emoji for that id.
    
    
    Additional properties: 
      Reference: [RealmEmoji](/api/models/realmemoji.md); Type: RealmEmoji
      
      Object containing details about an emoji. It has the
      following properties:
      
  
  - `realm_linkifiers` (optional)
    Type: Array<object>
    
    Present if `realm_linkifiers` is present in `fetch_event_types`.
    
    An ordered array of objects where each object describes a single
    [linkifier](/help/add-a-custom-linkifier).
    
    The order of the array reflects the order that each
    linkifier should be processed when linkifying messages
    and topics. By default, new linkifiers are ordered
    last. This order can be modified with [`PATCH
    /realm/linkifiers`](/api/reorder-linkifiers).
    
    Clients will receive an empty array unless the event queue is
    registered with the client capability `{"linkifier_url_template": true}`.
    See [`client_capabilities`](/api/register-queue#parameter-client_capabilities)
    parameter for how this can be specified.
    
    **Changes**: Before Zulip 7.0 (feature level 176), the
    `linkifier_url_template` client capability was not required. The
    requirement was added because linkifiers were updated to contain
    a URL template instead of a URL format string, which was a not
    backwards-compatible change.
    
    New in Zulip 4.0 (feature level 54). Clients can access this data for
    servers on earlier feature levels via the legacy `realm_filters` property.
    
    
    Items:
      Type: object
      
      - `pattern` (optional)
        Type: string
        
        The [Python regular expression](https://docs.python.org/3/howto/regex.html)
        pattern which represents the pattern that should be linkified on matching.
        
      
      - `url_template` (optional)
        Type: string
        
        The [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570.html) compliant URL
        template with which the pattern matching string should be linkified.
        
        **Changes**: New in Zulip 7.0 (feature level 176). This replaced `url_format`,
        which contained a URL format string.
        
      
      - `id` (optional)
        Type: integer
        
        The ID of the linkifier.
        
      
      Additional properties: false
  
  - `realm_filters` (optional)
    Type: Array<Array<integer | string>>
    
    Legacy property for [linkifiers](/help/add-a-custom-linkifier).
    Present if `realm_filters` is present in `fetch_event_types`.
    
    When present, this is always an empty array.
    
    **Changes**: Prior to Zulip 7.0 (feature level 176), this was
    an array of tuples, where each tuple described a linkifier. The first
    element of the tuple was a string regex pattern which represented the
    pattern to be linkified on matching, for example `"#(?P<id>[123])"`.
    The second element was a URL format string that the pattern should be
    linkified with. A URL format string for the above example would be
    `"https://realm.com/my_realm_filter/%(id)s"`. And the third element
    was the ID of the realm filter.
    
    **Deprecated** in Zulip 4.0 (feature level 54), replaced by the
    `realm_linkifiers` key.
    
    
    deprecated: true
    
    Items:
      Type: Array<integer | string>
      
      Items:
        Type: integer | string
        
        oneOf:
          Type: integer
        
          Type: string
  
  - `realm_playgrounds` (optional)
    Type: Array<RealmPlayground>
    
    Present if `realm_playgrounds` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary describes a
    [code playground](/help/code-blocks#code-playgrounds) configured for this Zulip organization.
    
    **Changes**: New in Zulip 4.0 (feature level 49).
    
    
    Items:
      Reference: [RealmPlayground](/api/models/realmplayground.md); Type: RealmPlayground
      
      Object containing details about a realm playground.
      
  
  - `realm_user_groups` (optional)
    Type: Array<UserGroup>
    
    Present if `realm_user_groups` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary describes a
    [user group](/help/user-groups) in the Zulip organization.
    
    Deactivated groups will only be included if `include_deactivated_groups`
    client capability is set to `true`.
    
    **Changes**: Prior to Zulip 10.0 (feature level 294), deactivated
    groups were included for all the clients.
    
    
    Items:
      Reference: [UserGroup](/api/models/usergroup.md); Type: UserGroup
      
      Object containing the user group's attributes.
      
  
  - `realm_bots` (optional)
    Type: Array<Bot>
    
    Present if `realm_bot` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary describes a bot that the
    current user can administer. If the current user is an organization
    administrator, this will include all bots in the organization. Otherwise,
    it will only include bots owned by the user (either because the user created
    the bot or an administrator transferred the bot's ownership to the user).
    
    **Changes**: Removed `avatar_url`, `bot_type`, `email`, `full_name`, `is_active`
    and `owner_id` fields from the dictionary in Zulip 12.0 (feature level 474).
    Clients can get all these data from the corresponding user object.
    
    Removed `api_key` field from the dictionary in Zulip 12.0 (feature level 474).
    Clients now use [`GET /bots/{bot_id}/api_key`](/api/get-bot-api-key)
    to get api key for the bot.
    
    
    Items:
      Reference: [Bot](/api/models/bot.md); Type: BasicBotBase & any
  
  - `realm_embedded_bots` (optional)
    Type: Array<object>
    
    Present if `realm_embedded_bots` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary describes an type of embedded
    bot that is available to be configured on this Zulip server.
    
    Clients only need these data if they contain UI for creating or administering bots.
    
    
    Items:
      Type: object
      
      Object containing details of an embedded bot. Embedded bots are an experimental
      feature not enabled in production yet.
      
      
      - `name` (optional)
        Type: string
        
        The name of the bot.
        
      
      - `config` (optional)
        Reference: [BotConfiguration](/api/models/botconfiguration.md); Type: BotConfiguration
        
        A dictionary of string key/value pairs, which describe the configuration
        for the bot. These are usually details like API keys, and are unique to
        the integration/bot. Can be an empty dictionary.
        
      
      Additional properties: false
  
  - `realm_incoming_webhook_bots` (optional)
    Type: Array<object>
    
    Present if `realm_incoming_webhook_bots` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary describes a type of incoming webhook
    integration that is available to be configured on this Zulip server.
    
    Clients only need these data if they contain UI for creating or administering bots.
    
    
    Items:
      Type: object
      
      Object containing details of the bot.
      
      
      - `name` (optional)
        Type: string
        
        A machine-readable unique name identifying the integration, all-lower-case without
        spaces.
        
      
      - `display_name` (optional)
        Type: string
        
        A human-readable display name identifying the integration that this bot implements,
        intended to be used in menus for selecting which integration to create.
        
        **Changes**: New in Zulip 8.0 (feature level 207).
        
      
      - `all_event_types` (optional)
        Type: Array<string>; nullable
        
        For incoming webhook integrations that support the Zulip server filtering incoming
        events, the list of event types supported by it.
        
        A null value will be present if this incoming webhook integration doesn't support
        such filtering.
        
        **Changes**: New in Zulip 8.0 (feature level 207).
        
        
        Items:
          Type: string
      
      - `config_options` (optional)
        Reference: [WebhookConfigOption](/api/models/webhookconfigoption.md); Type: Array<object>
        
        An array of configuration options that can be set when creating
        a bot user for this incoming webhook integration.
        
        This is an unstable API. Please discuss in chat.zulip.org before
        using it.
        
        **Changes**: As of Zulip 11.0 (feature level 403), this
        object is reserved for integration-specific configuration options
        that can be set when creating a bot user. Previously, this object
        also included optional webhook URL parameters, which are now
        specified in the `url_options` object.
        
        Before Zulip 10.0 (feature level 318), this field was named `config`,
        and was reserved for configuration data key-value pairs.
        
      
      - `url_options` (optional)
        Reference: [WebhookUrlOption](/api/models/webhookurloption.md); Type: Array<object>
        
        An array of optional URL parameter options for the incoming webhook
        integration. In the web app, these are used when
        [generating a URL for an integration](/help/generate-integration-url).
        
        **Changes**: Before Zulip 12.0 (feature level 485), `input_type`
        was named `validator`.
        
        New in Zulip 11.0 (feature level 403). Previously, these optional
        URL parameter options were included in the `config_options` object.
        
      
      Additional properties: false
  
  - `recent_private_conversations` (optional)
    Type: Array<object>
    
    Present if `recent_private_conversations` is present in `fetch_event_types`.
    
    An array of dictionaries containing data on all direct message and group direct message
    conversations that the user has received (or sent) messages in, organized by
    conversation. This data set is designed to support UI elements such as the
    "Direct messages" widget in the web application showing recent direct message
    conversations that the user has participated in.
    
    "Recent" is defined as the server's discretion; the original implementation
    interpreted that as "the 1000 most recent direct messages the user received".
    
    
    Items:
      Type: object
      
      Object describing a single recent direct conversation in the user's history.
      
      
      - `max_message_id` (optional)
        Type: integer
        
        The highest message ID of the conversation, intended to support sorting
        the conversations by recency.
        
      
      - `user_ids` (optional)
        Type: Array<integer>
        
        The list of users other than the current user in the direct message
        conversation. This will be an empty list for direct messages sent to
        oneself.
        
        
        Items:
          Type: integer
      
      Additional properties: false
  
  - `navigation_views` (optional)
    Type: Array<NavigationView>
    
    Present if `navigation_views` is present in `fetch_event_types`.
    An array of dictionaries containing data on all of the current user's
    navigation views.
    
    **Changes**: New in Zulip 11.0 (feature level 390).
    
    
    Items:
      Reference: [NavigationView](/api/models/navigationview.md); Type: NavigationView
      
      Represents a user's personal configuration for a specific
      navigation view (displayed most visibly at the top of the web
      application's left sidebar).
      
      Navigation views can be either an override to the default
      behavior of a built-in view, or a custom view.
      
      **Changes**: New in Zulip 11.0 (feature level 390).
      
  
  - `saved_snippets` (optional)
    Type: Array<SavedSnippet>
    
    Present if `saved_snippets` is present in `fetch_event_types`.
    
    An array of dictionaries containing data on all of the current user's
    saved snippets.
    
    **Changes**: New in Zulip 10.0 (feature level 297).
    
    
    Items:
      Reference: [SavedSnippet](/api/models/savedsnippet.md); Type: SavedSnippet
      
      Object containing the details of the saved snippet.
      
  
  - `subscriptions` (optional)
    Type: Array<Subscription>
    
    Present if `subscription` is present in `fetch_event_types`.
    
    A array of dictionaries where each dictionary describes the properties
    of a channel the user is subscribed to (as well as that user's
    personal per-channel settings).
    
    **Changes**: Removed `email_address` field from the dictionary
    in Zulip 8.0 (feature level 226).
    
    Removed `role` field from the dictionary
    in Zulip 6.0 (feature level 133).
    
    
    Items:
      Reference: [Subscription](/api/models/subscription.md); Type: Subscription
  
  - `unsubscribed` (optional)
    Type: Array<Subscription>
    
    Present if `subscription` is present in `fetch_event_types`.
    
    A array of dictionaries where each dictionary describes one of the
    channels the user has unsubscribed from but was previously subscribed to
    along with the subscription details.
    
    Unlike `never_subscribed`, the user might have messages in their personal
    message history that were sent to these channels.
    
    **Changes**: Prior to Zulip 10.0 (feature level 349), if a user was
    in `can_administer_channel_group` of a channel that they had
    unsubscribed from, but not an organization administrator, the channel
    in question would not be part of this array.
    
    Removed `email_address` field from the dictionary
    in Zulip 8.0 (feature level 226).
    
    Removed `role` field from the dictionary
    in Zulip 6.0 (feature level 133).
    
    
    Items:
      Reference: [Subscription](/api/models/subscription.md); Type: Subscription
  
  - `never_subscribed` (optional)
    Type: Array<BasicChannelBase & any>
    
    Present if `subscription` is present in `fetch_event_types`.
    
    A array of dictionaries where each dictionary describes one of the
    channels that is visible to the user and the user has never been subscribed
    to.
    
    Important for clients containing UI where one can browse channels to subscribe
    to.
    
    **Changes**: Before Zulip 10.0 (feature level 362), archived channels did
    not appear in this list, even if the `archived_channels` [client
    capability][client-capabilities] was declared by the client.
    
    Prior to Zulip 10.0 (feature level 349), if a user was
    in `can_administer_channel_group` of a channel that they never
    subscribed to, but not an organization administrator, the channel
    in question would not be part of this array.
    
    
    Items:
      Type: BasicChannelBase & any
      
      allOf:
        Reference: [BasicChannelBase](/api/models/basicchannelbase.md); Type: BasicChannelBase
        
        Object containing basic details about the channel.
        
      
        Type: any
        
        - `stream_id` (optional)
          Type: any
        
        - `name` (optional)
          Type: any
        
        - `is_archived` (optional)
          Type: any
        
        - `description` (optional)
          Type: any
        
        - `date_created` (optional)
          Type: any
        
        - `creator_id` (optional)
          Type: any; nullable
        
        - `invite_only` (optional)
          Type: any
        
        - `rendered_description` (optional)
          Type: any
        
        - `is_web_public` (optional)
          Type: any
        
        - `stream_post_policy` (optional)
          Type: any
        
        - `message_retention_days` (optional)
          Type: any; nullable
        
        - `default_push_notifications` (optional)
          Type: any
        
        - `history_public_to_subscribers` (optional)
          Type: any
        
        - `topics_policy` (optional)
          Type: any
        
        - `first_message_id` (optional)
          Type: any; nullable
        
        - `folder_id` (optional)
          Type: any; nullable
        
        - `is_recently_active` (optional)
          Type: any
        
        - `is_announcement_only` (optional)
          Type: any
        
        - `can_add_subscribers_group` (optional)
          Type: any
        
        - `can_remove_subscribers_group` (optional)
          Type: any
        
        - `can_administer_channel_group` (optional)
          Type: any
        
        - `can_delete_any_message_group` (optional)
          Type: any
        
        - `can_delete_own_message_group` (optional)
          Type: any
        
        - `can_move_messages_out_of_channel_group` (optional)
          Type: any
        
        - `can_move_messages_within_channel_group` (optional)
          Type: any
        
        - `can_send_message_group` (optional)
          Type: any
        
        - `can_subscribe_group` (optional)
          Type: any
        
        - `can_resolve_topics_group` (optional)
          Type: any
        
        - `can_create_topic_group` (optional)
          Type: any
        
        - `subscriber_count` (optional)
          Type: any
        
        - `stream_weekly_traffic` (optional)
          Type: integer; nullable
          
          The average number of messages sent to the channel per week, as
          estimated based on recent weeks, rounded to the nearest integer.
          
          If `null`, the channel was recently created and there is
          insufficient data to estimate the average traffic.
          
        
        - `subscribers` (optional)
          Type: Array<integer>
          
          A list of user IDs of users who are subscribed
          to the channel. Included only if `include_subscribers` is `true`.
          
          If a user is not allowed to know the subscribers for
          a channel, we will send an empty array. API authors
          should use other data to determine whether users like
          guest users are forbidden to know the subscribers.
          
          
          Items:
            Type: integer
        
        - `partial_subscribers` (optional)
          Type: Array<integer>
          
          If [`include_subscribers="partial"`](/api/get-subscriptions#parameter-include_subscribers)
          was requested, the server may, at its discretion, send a
          `partial_subscribers` list rather than a `subscribers` list
          for channels with a large number of subscribers.
          
          The `partial_subscribers` list contains an arbitrary
          subset of the channel's subscribers that is guaranteed
          to include all bot user subscribers as well as all
          users who have been active in the last 14 days, but
          otherwise can be chosen arbitrarily by the server.
          
          If a user is not allowed to know the subscribers for
          a channel, we will send an empty array. API authors
          should use other data to determine whether users like
          guest users are forbidden to know the subscribers.
          
          **Changes**: New in Zulip 11.0 (feature level 412).
          
          
          Items:
            Type: integer
        
        Additional properties: false
  
  - `channel_folders` (optional)
    Type: Array<ChannelFolder>
    
    Present if `channel_folders` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary describes one
    of the channel folders in the organization.
    
    Only channel folders with one or more public web channels are
    visible to spectators.
    
    **Changes**: New in Zulip 11.0 (feature level 389).
    
    
    Items:
      Reference: [ChannelFolder](/api/models/channelfolder.md); Type: ChannelFolder
      
      Object containing the channel folder's attributes.
      
  
  - `unread_msgs` (optional)
    Type: object
    
    Present if `message` and `update_message_flags` are both present in
    `event_types`.
    
    A set of data structures describing the conversations containing
    the 50000 most recent unread messages the user has received. This will usually
    contain every unread message the user has received, but clients should support
    users with even more unread messages (and not hardcode the number 50000).
    
    
    - `count` (optional)
      Type: integer
      
      The total number of unread messages to display. This includes one-on-one and group
      direct messages, as well as channel messages that are not [muted](/help/mute-a-topic).
      
      **Changes**: Before Zulip 8.0 (feature level 213), the unmute and follow
      topic features were not handled correctly in calculating this field.
      
    
    - `pms` (optional)
      Type: Array<object>
      
      An array of objects where each object contains details of unread
      one-on-one direct messages with a specific user.
      
      Note that it is possible for a message that the current user sent
      to the specified user to be marked as unread and thus appear here.
      
      
      Items:
        Type: object
        
        - `other_user_id` (optional)
          Type: integer
          
          The user ID of the other participant in this one-on-one direct
          message conversation. Will be the current user's ID for messages
          that they sent in a one-on-one direct message conversation with
          themself.
          
          **Changes**: New in Zulip 5.0 (feature level 119), replacing
          the less clearly named `sender_id` field.
          
        
        - `sender_id` (optional)
          Type: integer
          
          Old name for the `other_user_id` field. Clients should access
          this field in Zulip server versions that do not yet support
          `other_user_id`.
          
          **Changes**: Deprecated in Zulip 5.0 (feature level 119).
          We expect to provide a next version of the full `unread_msgs`
          API before removing this legacy name.
          
          
          deprecated: true
        
        - `unread_message_ids` (optional)
          Type: Array<integer>
          
          The message IDs of the recent unread direct messages sent
          by either user in this one-on-one direct message conversation,
          sorted in ascending order.
          
          
          Items:
            Type: integer
        
        Additional properties: false
    
    - `streams` (optional)
      Type: Array<object>
      
      An array of dictionaries where each dictionary contains details of all
      unread messages of a single subscribed channel. This includes muted channels
      and muted topics, even though those messages are excluded from `count`.
      
      **Changes**: Prior to Zulip 5.0 (feature level 90), these objects
      included a `sender_ids` property, which listed the set of IDs of
      users who had sent the unread messages.
      
      
      Items:
        Type: object
        
        - `topic` (optional)
          Type: string
          
          The topic under which the messages were sent.
          
          Note that the empty string topic may have been rewritten by the server
          to the value of `realm_empty_topic_display_name` found in the
          [`POST /register`](/api/register-queue) response depending on the value
          of the `empty_topic_name` [client capability][client-capabilities].
          
          **Changes**: The `empty_topic_name` client capability is new in
          Zulip 10.0 (feature level 334).
          
          [client-capabilities]: /api/register-queue#parameter-client_capabilities
          
        
        - `stream_id` (optional)
          Type: integer
          
          The ID of the channel to which the messages were sent.
          
        
        - `unread_message_ids` (optional)
          Type: Array<integer>
          
          The message IDs of the recent unread messages sent in this channel,
          sorted in ascending order.
          
          
          Items:
            Type: integer
        
        Additional properties: false
    
    - `huddles` (optional)
      Type: Array<object>
      
      An array of objects where each object contains details of unread
      group direct messages with a specific group of users.
      
      
      Items:
        Type: object
        
        - `user_ids_string` (optional)
          Type: string
          
          A string containing the IDs of all users in the group
          direct message conversation, including the current user,
          separated by commas and sorted numerically; for example:
          `"1,2,3"`.
          
        
        - `unread_message_ids` (optional)
          Type: Array<integer>
          
          The message IDs of the recent unread messages which have been sent in
          this group direct message conversation, sorted in ascending order.
          
          
          Items:
            Type: integer
        
        Additional properties: false
    
    - `mentions` (optional)
      Type: Array<integer>
      
      Array containing the IDs of all unread messages in which the user was
      mentioned directly, and unread [non-muted](/help/mute-a-topic) messages
      in which the user was mentioned through a wildcard.
      
      **Changes**: Before Zulip 8.0 (feature level 213), the unmute and follow
      topic features were not handled correctly in calculating this field.
      
      
      Items:
        Type: integer
    
    - `old_unreads_missing` (optional)
      Type: boolean
      
      Whether this data set was truncated because the user has too many
      unread messages. When truncation occurs, only the most recent
      `MAX_UNREAD_MESSAGES` (currently 50000) messages will be considered
      when forming this response. When `true`, we recommend that clients
      display a warning, as they are likely to produce erroneous results
      until reloaded with the user having fewer than `MAX_UNREAD_MESSAGES`
      unread messages.
      
      **Changes**: New in Zulip 4.0 (feature level 44).
      
    
    Additional properties: false
  
  - `starred_messages` (optional)
    Type: Array<integer>
    
    Present if `starred_messages` is present in `fetch_event_types`.
    
    Array containing the IDs of all messages which have been
    [starred](/help/star-a-message) by the user.
    
    
    Items:
      Type: integer
  
  - `streams` (optional)
    Type: Array<BasicChannel>
    
    Present if `stream` is present in `fetch_event_types`.
    
    Array of dictionaries where each dictionary contains details about
    a single channel in the organization that is visible to the user.
    
    For organization administrators, this will include all private channels
    in the organization.
    
    **Changes**: Before Zulip 11.0 (feature level 378), archived channels
    did not appear in this list, even if the `archived_channels` [client
    capability][client-capabilities] was declared by the client.
    
    As of Zulip 8.0 (feature level 205), this will include all web-public
    channels in the organization as well.
    
    
    Items:
      Reference: [BasicChannel](/api/models/basicchannel.md); Type: BasicChannelBase & any
  
  - `realm_default_streams` (optional)
    Type: Array<integer>
    
    Present if `default_streams` is present in `fetch_event_types`.
    
    An array of IDs of all the [default channels](/help/set-default-streams-for-new-users)
    in the organization.
    
    **Changes**: Before Zulip 10.0 (feature level 330), we sent
    array of dictionaries where each dictionary contained details
    about a single default stream for the Zulip organization.
    
    
    Items:
      Type: integer
  
  - `realm_default_stream_groups` (optional)
    Type: Array<DefaultChannelGroup>
    
    Present if `default_stream_groups` is present in `fetch_event_types`.
    
    An array of dictionaries where each dictionary contains details
    about a single default channel group configured for this
    Zulip organization.
    
    Default channel groups are an experimental feature.
    
    
    Items:
      Reference: [DefaultChannelGroup](/api/models/defaultchannelgroup.md); Type: DefaultChannelGroup
      
      Dictionary containing details of a default channel
      group.
      
  
  - `stop_words` (optional)
    Type: Array<string>
    
    Present if `stop_words` is present in `fetch_event_types`.
    
    An array containing the stop words used by the Zulip server's
    full-text search implementation. Useful for showing helpful
    error messages when a search returns limited results because
    a stop word in the query was ignored.
    
    
    Items:
      Type: string
  
  - `user_status` (optional)
    Type: object
    
    Present if `user_status` is present in `fetch_event_types`.
    
    A dictionary which contains the [status](/help/status-and-availability)
    of all users in the Zulip organization who have set a status.
    
    **Changes**: The emoji parameters are new in Zulip 5.0 (feature level 86).
    Previously, Zulip did not support emoji associated with statuses.
    
    
    Additional properties: 
      Type: any & UserStatus
      
      allOf:
        Type: any
        
        `{user_id}`: Object containing the status details of a user
        with the key of the object being the ID of the user.
        
      
        Reference: [UserStatus](/api/models/userstatus.md); Type: UserStatus
  
  - `user_settings` (optional)
    Type: object
    
    Present if `user_settings` is present in `fetch_event_types`.
    
    A dictionary containing the user's personal settings.
    
    **Changes**: In Zulip 12.0 (feature level 439), removed deprecated,
    duplicate copies of many of these user settings from the top-level object.
    Previously, clients that did not include the `user_settings_object`
    [client capability][client-capabilities] and included `update_display_settings`
    or `update_global_notifications` in `fetch_event_types` would receive those
    user settings that predated feature level 89 in the top-level response.
    
    In Zulip 10.0 (feature level 364), removed the `dense_mode` setting as we
    now have `web_font_size_px` and `web_line_height_percent` settings for
    more control.
    
    New in Zulip 5.0 (feature level 89). Previously, user settings appeared
    in the top-level object; see the `user_settings_object`
    [client capability][client-capabilities] for backwards-compatibility.
    
    [client-capabilities]: /api/register-queue#parameter-client_capabilities
    
    
    - `twenty_four_hour_time` (optional)
      Type: boolean; nullable
      
      Whether time should be [displayed in 24-hour notation](/help/change-the-time-format).
      
      A `null` value indicates that the client should use the default time
      format for the user's locale.
      
      **Changes**: Prior to Zulip 11.0 (feature level 408), `null`
      was not a valid value for this setting. Note that it was not possible
      to actually set the time format to `null` at this feature level.
      
    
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
      
    
    - `starred_message_counts` (optional)
      Type: boolean
      
      Whether clients should display the [number of starred
      messages](/help/star-a-message#display-the-number-of-starred-messages).
      
    
    - `receives_typing_notifications` (optional)
      Type: boolean
      
      Whether the user is configured to receive typing notifications from
      other users. The server will only deliver typing notifications events
      to users who for whom this is enabled.
      
      **Changes**: New in Zulip 9.0 (feature level 253). Previously, there were
      only options to disable sending typing notifications.
      
    
    - `web_suggest_update_timezone` (optional)
      Type: boolean
      
      Whether the user should be shown an alert, offering to update their
      [profile time zone](/help/change-your-timezone), when the time displayed
      for the profile time zone differs from the current time displayed by the
      time zone configured on their device.
      
      **Changes**: New in Zulip 10.0 (feature level 329).
      
    
    - `fluid_layout_width` (optional)
      Type: boolean
      
      Whether to use the [maximum available screen width](/help/enable-full-width-display)
      for the web app's center panel (message feed, recent conversations) on wide screens.
      
    
    - `high_contrast_mode` (optional)
      Type: boolean
      
      This setting is reserved for use to control variations in Zulip's design
      to help visually impaired users.
      
    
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
      
    
    - `translate_emoticons` (optional)
      Type: boolean
      
      Whether to [translate emoticons to emoji](/help/configure-emoticon-translations)
      in messages the user sends.
      
    
    - `display_emoji_reaction_users` (optional)
      Type: boolean
      
      Whether to display the names of reacting users on a message.
      
      When enabled, clients should display the names of reacting
      users, rather than a count, for messages with few total
      reactions. The ideal cutoff may depend on the space
      available for displaying reactions; the official web
      application displays names when 3 or fewer total reactions
      are present with this setting enabled.
      
      **Changes**: New in Zulip 6.0 (feature level 125).
      
    
    - `default_language` (optional)
      Type: string
      
      What [default language](/help/change-your-language) to use for the account.
      
      This controls both the Zulip UI as well as email notifications sent to the user.
      
      The value needs to be a standard language code that the Zulip server has
      translation data for; for example, `"en"` for English or `"de"` for German.
      
    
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
      
    
    - `web_escape_navigates_to_home_view` (optional)
      Type: boolean
      
      Whether the escape key navigates to the
      [configured home view](/help/configure-home-view).
      
      **Changes**: New in Zulip 8.0 (feature level 219). Previously, this
      was called `escape_navigates_to_default_view`, which was new in Zulip
      5.0 (feature level 107).
      
    
    - `left_side_userlist` (optional)
      Type: boolean
      
      Whether the users list on left sidebar in narrow windows.
      
      This feature is not heavily used and is likely to be reworked.
      
    
    - `emojiset` (optional)
      Type: string
      
      The user's configured [emoji set](/help/emoji-and-emoticons#use-emoticons),
      used to display emoji to the user everywhere they appear in the UI.
      
      - "google" - Google modern
      - "twitter" - Twitter
      - "text" - Plain text
      
    
    - `demote_inactive_streams` (optional)
      Type: integer
      
      Whether to [hide inactive channels](/help/manage-inactive-channels) in the left sidebar.
      
      - 1 - Automatic
      - 2 - Always
      - 3 - Never
      
    
    - `user_list_style` (optional)
      Type: integer
      
      The style selected by the user for the right sidebar user list.
      
      - 1 - Compact
      - 2 - With status
      - 3 - With avatar and status
      
      **Changes**: New in Zulip 6.0 (feature level 141).
      
    
    - `web_animate_image_previews` (optional)
      Type: string
      
      Controls how animated images should be played in the message feed in the web/desktop application.
      
      - "always" - Always play the animated images in the message feed.
      - "on_hover" - Play the animated images on hover over them in the message feed.
      - "never" - Never play animated images in the message feed.
      
      **Changes**: New in Zulip 9.0 (feature level 275).
      
    
    - `web_stream_unreads_count_display_policy` (optional)
      Type: integer
      
      Configuration for which channels should be displayed with a numeric unread count in the left sidebar.
      Channels that do not have an unread count will have a simple dot indicator for whether there are any
      unread messages.
      
      - 1 - All channels
      - 2 - Unmuted channels and topics
      - 3 - No channels
      
      **Changes**: New in Zulip 8.0 (feature level 210).
      
    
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
      
    
    - `web_left_sidebar_topics_order` (optional)
      Type: integer
      
      Whether the web/desktop application's left sidebar lists a
      channel's resolved topics after its unresolved ones.
      Subscriptions can override this per channel with the
      subscription property of the same name.
      
      - 1 - All topics in order of recent activity
      - 2 - Resolved topics after unresolved topics
      
      **Changes**: New in Zulip 14.0 (feature level 525).
      
    
    - `web_left_sidebar_show_channel_folders` (optional)
      Type: boolean
      
      Determines whether [channel folders](/help/channel-folders)
      are used to organize how channels are displayed in the
      web/desktop application's left sidebar.
      
      **Changes**: New in Zulip 11.0 (feature level 411).
      
    
    - `web_left_sidebar_unreads_count_summary` (optional)
      Type: boolean
      
      Determines whether the web/desktop application's left sidebar displays
      the unread message count summary.
      
      **Changes**: New in Zulip 11.0 (feature level 398).
      
    
    - `timezone` (optional)
      Type: string
      
      The IANA identifier of the user's [profile time zone](/help/change-your-timezone),
      which is used primarily to display the user's local time to other users.
      
    
    - `enter_sends` (optional)
      Type: boolean
      
      Whether the user setting for [sending on pressing Enter](/help/configure-send-message-keys)
      in the compose box is enabled.
      
    
    - `enable_drafts_synchronization` (optional)
      Type: boolean
      
      A boolean parameter to control whether synchronizing drafts is enabled for
      the user. When synchronization is disabled, all drafts stored in the server
      will be automatically deleted from the server.
      
      This does not do anything (like sending events) to delete local copies of
      drafts stored in clients.
      
    
    - `enable_stream_desktop_notifications` (optional)
      Type: boolean
      
      Enable visual desktop notifications for channel messages.
      
    
    - `enable_stream_email_notifications` (optional)
      Type: boolean
      
      Enable email notifications for channel messages.
      
    
    - `enable_stream_push_notifications` (optional)
      Type: boolean
      
      Enable mobile notifications for channel messages.
      
    
    - `enable_stream_audible_notifications` (optional)
      Type: boolean
      
      Enable audible desktop notifications for channel messages.
      
    
    - `notification_sound` (optional)
      Type: string
      
      Notification sound name.
      
    
    - `enable_desktop_notifications` (optional)
      Type: boolean
      
      Enable visual desktop notifications for direct messages and @-mentions.
      
    
    - `enable_sounds` (optional)
      Type: boolean
      
      Enable audible desktop notifications for direct messages and
      @-mentions.
      
    
    - `enable_followed_topic_desktop_notifications` (optional)
      Type: boolean
      
      Enable visual desktop notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `enable_followed_topic_email_notifications` (optional)
      Type: boolean
      
      Enable email notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `enable_followed_topic_push_notifications` (optional)
      Type: boolean
      
      Enable push notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `enable_followed_topic_audible_notifications` (optional)
      Type: boolean
      
      Enable audible desktop notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `email_notifications_batching_period_seconds` (optional)
      Type: integer
      
      The duration (in seconds) for which the server should wait to batch
      email notifications before sending them.
      
    
    - `enable_offline_email_notifications` (optional)
      Type: boolean
      
      Enable email notifications for direct messages and @-mentions received
      when the user is offline.
      
    
    - `enable_offline_push_notifications` (optional)
      Type: boolean
      
      Enable mobile notification for direct messages and @-mentions received
      when the user is offline.
      
    
    - `enable_online_push_notifications` (optional)
      Type: boolean
      
      Enable mobile notification for direct messages and @-mentions received
      when the user is online.
      
    
    - `enable_digest_emails` (optional)
      Type: boolean
      
      Enable digest emails when the user is away.
      
    
    - `enable_marketing_emails` (optional)
      Type: boolean
      
      Enable marketing emails. Has no function outside Zulip Cloud.
      
    
    - `enable_login_emails` (optional)
      Type: boolean
      
      Enable email notifications for new logins to account.
      
    
    - `message_content_in_email_notifications` (optional)
      Type: boolean
      
      Include the message's content in email notifications for new messages.
      
    
    - `pm_content_in_desktop_notifications` (optional)
      Type: boolean
      
      Include content of direct messages in desktop notifications.
      
    
    - `wildcard_mentions_notify` (optional)
      Type: boolean
      
      Whether wildcard mentions (E.g. @**all**) should send notifications
      like a personal mention.
      
    
    - `enable_followed_topic_wildcard_mentions_notify` (optional)
      Type: boolean
      
      Whether wildcard mentions (e.g., @**all**) in messages sent to followed topics
      should send notifications like a personal mention.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `desktop_icon_count_display` (optional)
      Type: integer
      
      Unread count badge (appears in desktop sidebar and browser tab)
      
      - 1 - All unread messages
      - 2 - DMs, mentions, and followed topics
      - 3 - DMs and mentions
      - 4 - None
      
      **Changes**: In Zulip 8.0 (feature level 227), added `DMs, mentions,
      and followed topics` option, renumbering the options to insert it in
      order.
      
    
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
      
    
    - `automatically_follow_topics_policy` (optional)
      Type: integer
      
      Which [topics to follow automatically](/help/mute-a-topic).
      
      - 1 - Topics the user participates in
      - 2 - Topics the user sends a message to
      - 3 - Topics the user starts
      - 4 - Never
      
      **Changes**: New in Zulip 8.0 (feature level 214).
      
    
    - `automatically_unmute_topics_in_muted_streams_policy` (optional)
      Type: integer
      
      Which [topics to unmute automatically in muted channels](/help/mute-a-topic).
      
      - 1 - Topics the user participates in
      - 2 - Topics the user sends a message to
      - 3 - Topics the user starts
      - 4 - Never
      
      **Changes**: New in Zulip 8.0 (feature level 214).
      
    
    - `automatically_follow_topics_where_mentioned` (optional)
      Type: boolean
      
      Whether the server will automatically mark the user as following
      topics where the user is mentioned.
      
      **Changes**: New in Zulip 8.0 (feature level 235).
      
    
    - `resolved_topic_notice_auto_read_policy` (optional)
      Type: string
      
      Controls whether the resolved-topic notices are marked as read.
      
      - "always" - Always mark resolved-topic notices as read.
      - "except_followed" - Mark resolved-topic notices as read in topics not followed by the user.
      - "never" - Never mark resolved-topic notices as read.
      
      **Changes**: New in Zulip 11.0 (feature level 385).
      
    
    - `presence_enabled` (optional)
      Type: boolean
      
      Display the presence status to other users when online.
      
    
    - `available_notification_sounds` (optional)
      Type: Array<string>
      
      Array containing the names of the notification sound options
      supported by this Zulip server. Only relevant to support UI
      for configuring notification sounds.
      
      
      Items:
        Type: string
    
    - `emojiset_choices` (optional)
      Type: Array<object>
      
      Array of dictionaries where each dictionary describes an emoji set
      supported by this version of the Zulip server.
      
      Only relevant to clients with configuration UI for choosing an emoji set;
      the currently selected emoji set is available in the `emojiset` key.
      
      See [PATCH /settings](/api/update-settings) for details on
      the meaning of this setting.
      
      
      Items:
        Type: object
        
        Object describing a emoji set.
        
        
        - `key` (optional)
          Type: string
          
          The key or the name of the emoji set which will be the value
          of `emojiset` if this emoji set is chosen.
          
        
        - `text` (optional)
          Type: string
          
          The text describing the emoji set.
          
        
        Additional properties: false
    
    - `send_private_typing_notifications` (optional)
      Type: boolean
      
      Whether the user has chosen to send [typing
      notifications](/help/typing-notifications)
      when composing direct messages. The client should send typing
      notifications for direct messages if and only if this setting is enabled.
      
      **Changes**: New in Zulip 5.0 (feature level 105).
      
    
    - `send_stream_typing_notifications` (optional)
      Type: boolean
      
      Whether the user has chosen to send [typing
      notifications](/help/typing-notifications)
      when composing channel messages. The client should send typing
      notifications for channel messages if and only if this setting is enabled.
      
      **Changes**: New in Zulip 5.0 (feature level 105).
      
    
    - `send_read_receipts` (optional)
      Type: boolean
      
      Whether other users are allowed to see whether you've
      read messages.
      
      **Changes**: New in Zulip 5.0 (feature level 105).
      
    
    - `allow_private_data_export` (optional)
      Type: boolean
      
      Whether organization administrators are allowed to
      export your private data.
      
      **Changes**: New in Zulip 10.0 (feature level 293).
      
    
    - `email_address_visibility` (optional)
      Reference: [EmailAddressVisibility](/api/models/emailaddressvisibility.md); Type: EmailAddressVisibility
      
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
      
    
    - `web_navigate_to_sent_message` (optional)
      Type: boolean
      
      Web/desktop app setting for whether the user's view should
      automatically go to the conversation where they sent a message.
      
      **Changes**: New in Zulip 9.0 (feature level 268). Previously,
      this behavior was not configurable.
      
    
    - `web_right_click_opens_message_actions_menu` (optional)
      Type: boolean
      
      Web/desktop app setting for whether right-clicking on a message
      opens the message actions menu instead of the browser's context menu.
      
      **Changes**: New in Zulip 14.0 (feature level 526).
      
    
    Additional properties: false
  
  - `user_topics` (optional)
    Type: Array<object>
    
    Present if `user_topic` is present in `fetch_event_types`.
    
    **Changes**: New in Zulip 6.0 (feature level 134), deprecating and
    replacing the previous `muted_topics` structure.
    
    
    Items:
      Type: object
      
      Object describing the user's configuration for a given topic.
      
      
      - `stream_id` (optional)
        Type: integer
        
        The ID of the channel to which the topic belongs.
        
      
      - `topic_name` (optional)
        Type: string
        
        The name of the topic.
        
        Note that the empty string topic may have been rewritten by the server to
        the value of `realm_empty_topic_display_name` found in the [`POST /register`](/api/register-queue)
        response depending on the value of the `empty_topic_name` [client capability][client-capabilities].
        
        **Changes**: The `empty_topic_name` client capability is new in
        Zulip 10.0 (feature level 334).
        
        [client-capabilities]: /api/register-queue#parameter-client_capabilities
        
      
      - `last_updated` (optional)
        Type: integer
        
        An integer UNIX timestamp representing when the user-topic
        relationship was changed.
        
      
      - `visibility_policy` (optional)
        Type: integer
        
        An integer indicating the user's visibility configuration for
        the topic.
        
        - 1 = Muted. Used to record [muted topics](/help/mute-a-topic).
        - 2 = Unmuted. Used to record [unmuted topics](/help/mute-a-topic).
        - 3 = Followed. Used to record [followed topics](/help/follow-a-topic).
        
        **Changes**: In Zulip 7.0 (feature level 219), added followed as
        a visibility policy option.
        
        In Zulip 7.0 (feature level 170), added unmuted as a visibility
        policy option.
        
      
      Additional properties: false
  
  - `has_zoom_token` (optional)
    Type: boolean
    
    Present if `video_calls` is present in `fetch_event_types`.
    
    A boolean which signifies whether the user has a Zoom token and has thus
    completed OAuth flow for the [Zoom integration](/help/configure-call-provider).
    Clients need to know whether initiating Zoom OAuth is required before
    creating a Zoom call.
    
  
  - `has_webex_token` (optional)
    Type: boolean
    
    Present if `video_calls` is present in `fetch_event_types`.
    
    A boolean that denotes whether the user has completed the OAuth flow for
    the [Webex integration](/help/configure-call-provider). Clients need to
    know whether initiating Webex OAuth flow is required before creating a
    Webex call.
    
    **Changes**: New in Zulip 12.0 (feature level 493).
    
  
  - `has_google_meet_token` (optional)
    Type: boolean
    
    Present if `video_calls` is present in `fetch_event_types`.
    
    A boolean that denotes whether the user has completed the OAuth flow for
    the [Google Meet integration](/help/configure-call-provider). Clients need
    to know whether initiating Google Meet OAuth flow is required before
    creating a Google Meet call.
    
    **Changes**: New in Zulip 13.0 (feature level 514).
    
  
  - `giphy_api_key` (optional)
    Type: string
    
    Present if `giphy` is present in `fetch_event_types`.
    
    GIPHY's client-side SDKs needs this API key to use the GIPHY API.
    GIPHY API keys are not secret (their main purpose appears to be
    allowing GIPHY to block a problematic app). Please don't use our API
    key for an app unrelated to Zulip.
    
    Developers of clients should also read the
    [GIPHY API TOS](https://support.giphy.com/hc/en-us/articles/360028134111-GIPHY-API-Terms-of-Service-)
    before using this API key.
    
    **Changes**: Added in Zulip 4.0 (feature level 47).
    
  
  - `tenor_api_key` (optional)
    Type: string
    
    Present if `tenor` is present in `fetch_event_types`.
    
    Tenor API keys are meant to be sent to the clients, see the
    examples in the [Tenor Endpoints documentation](https://developers.google.com/tenor/guides/endpoints).
    Please don't use our API key for an app unrelated to Zulip.
    
    Developers of clients are recommended to use their Zulip client string,
    like `ZulipFlutter`, as the `client` in the Tenor API to differentiate
    across clients as per the [Tenor Endpoints documentation](https://developers.google.com/tenor/guides/endpoints).
    
    Developers of clients should also read the
    [Tenor API TOS](https://developers.google.com/tenor/guides/api-terms).
    
    **Changes**: New in Zulip 12.0 (feature level 442).
    
  
  - `klipy_api_key` (optional)
    Type: string
    
    Present if `klipy` is present in `fetch_event_types`.
    
    KLIPY API keys are meant to be sent to the clients, see the
    best practices in the [Migrate from Tenor documentation](https://docs.klipy.com/migrate-from-tenor/search#Best-practices).
    Please don't use our API key for an app unrelated to Zulip.
    
    **Changes**: New in Zulip 12.0 (feature level 486).
    
  
  - `devices` (optional)
    Type: object
    
    Present if `device` is present in `fetch_event_types`.
    
    Dictionary where each entry describes the user's logged-in devices,
    registered using [`POST /register_client_device`](/api/register-client-device).
    
    **Changes**: New in Zulip 12.0 (feature level 468).
    
    
    Additional properties: 
      Type: object
      
      `{device_id}`: Dictionary containing the details of
      a device with the device ID as the key.
      
      
      - `push_key_id` (optional)
        Type: integer; nullable
        
        ID to reference the encryption key used to encrypt
        push notifications sent to the device.
        
      
      - `push_token_id` (optional)
        Type: string; nullable
        
        ID to reference the token provided by FCM/APNs to the device,
        which is registered to the push bouncer service.
        
      
      - `pending_push_token_id` (optional)
        Type: string; nullable
        
        ID to reference the token provided by FCM/APNs to the device,
        whose registration is in progress to the push bouncer service.
        
      
      - `push_token_last_updated_timestamp` (optional)
        Type: integer; nullable
        
        The UNIX timestamp for the last time when `pending_push_token_id`
        was set to a new non-null value, in UTC seconds.
        
      
      - `push_registration_error_code` (optional)
        Type: string; nullable
        
        If the push registration failed, a [Zulip API error
        code](/api/rest-error-handling) indicating the type of
        failure that occurred.
        
        The following error codes have recommended client behavior:
        
        - `"INVALID_BOUNCER_PUBLIC_KEY"` - Inform the user to update app.
        - `"REQUEST_EXPIRED` - Retry with a fresh payload.
        
      
      Additional properties: false
  
  - `receives_typing_notifications` (optional)
    Type: boolean
    
    Whether the user is configured to receive typing notifications from other
    users. The server will only deliver typing notifications events to users who
    for whom this is enabled.
    
    **Changes**: New in Zulip 9.0 (feature level 253). Previously, there were
    only options to disable sending typing notifications.
    
  
  - `realm_message_edit_history_visibility_policy` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    What typesof message edit history are accessible to users via
    [message edit history](/help/view-a-messages-edit-history).
    
    - "all" = All edit history is visible.
    - "moves" = Only moves are visible.
    - "none" = No edit history is visible.
    
    **Changes**: New in Zulip 10.0 (feature level 358), replacing the previous
    `allow_edit_history` boolean setting; `true` corresponds to `all`,
    and `false` to `none`.
    
  
  - `realm_allow_edit_history` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether this organization is configured to allow users to access
    [message edit history](/help/view-a-messages-edit-history).
    
    The value of `realm_allow_edit_history` is set as `false` if the
    `realm_message_edit_history_visibility_policy` is configured as "None"
    and `true` if it is configured as "Moves only" or "All".
    
    **Changes**: Deprecated in Zulip 10.0 (feature level 358) and will be
    removed in the future, as it is an inaccurate version
    `realm_message_edit_history_visibility_policy`, which replaces this field.
    
    
    deprecated: true
  
  - `realm_can_add_custom_emoji_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to add custom emoji in the organization.
      
      **Changes**: New in Zulip 10.0 (feature level 307). Previously, this
      permission was controlled by the enum `add_custom_emoji_policy`. Values
      were 1=Members, 2=Admins, 3=Full members, 4=Moderators.
      
      Before Zulip 5.0 (feature level 85), the `realm_add_emoji_by_admins_only`
      boolean setting controlled this permission; `true` corresponded to `Admins`,
      and `false` to `Everyone`.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_add_subscribers_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to add subscribers to channels in the organization.
      
      **Changes**: New in Zulip 10.0 (feature level 341). Previously, this
      permission was controlled by the enum `invite_to_stream_policy`. Values
      were 1=Members, 2=Admins, 3=Full members, 4=Moderators.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_delete_any_message_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to delete any message in the organization.
      
      Note that a user must also be able to access the content of a message
      in order to delete it. See [channel permissions](/help/channel-permissions)
      for information about content access for channel messages. For direct
      messages, the user must have received or sent the direct message to
      have content access.
      
      **Changes**: New in Zulip 10.0 (feature level 281). Previously, this
      permission was limited to administrators only and was uneditable.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_delete_own_message_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to delete messages that they have sent in the
      organization.
      
      **Changes**: New in Zulip 10.0 (feature level 291). Previously, this
      permission was controlled by the enum `delete_own_message_policy`. Values
      were 1=Members, 2=Admins, 3=Full members, 4=Moderators, 5=Everyone.
      
      Before Zulip 5.0 (feature level 101), the `allow_message_deleting` boolean
      setting controlled this permission; `true` corresponded to `Everyone`, and
      `false` to `Admins`.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_set_delete_message_policy_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to change per-channel `can_delete_any_message_group`
      and `can_delete_own_message_group` permission settings. Note that the user
      must be a member of both this group and the `can_administer_channel_group`
      of the channel whose message delete settings they want to change.
      
      Organization administrators can always change these settings of
      every channel.
      
      **Changes**: New in Zulip 11.0 (feature level 407).
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_set_topics_policy_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to change per-channel `topics_policy` setting. Note that
      the user must be a member of both this group and the `can_administer_channel_group`
      of the channel whose `topics_policy` they want to change.
      
      Organization administrators can always change the `topics_policy` setting of
      every channel.
      
      **Changes**: New in Zulip 11.0 (feature level 392).
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_invite_users_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to send email invitations for inviting other users
      to the organization.
      
      **Changes**: New in Zulip 10.0 (feature level 321). Previously, this
      permission was controlled by the enum `invite_to_realm_policy`. Values
      were 1=Members, 2=Admins, 3=Full members, 4=Moderators, 6=Nobody.
      
      Before Zulip 4.0 (feature level 50), the `invite_by_admins_only` boolean
      setting controlled this permission; `true` corresponded to `Admins`, and
      `false` to `Members`.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_mention_many_users_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to use wildcard mentions in large channels.
      
      All users will receive a warning/reminder when using mentions in large
      channels, even when permitted to do so.
      
      **Changes**: New in Zulip 10.0 (feature level 352). Previously, this
      permission was controlled by the enum `wildcard_mention_policy`.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_move_messages_between_channels_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to move messages from one channel to another
      in the organization.
      
      **Changes**: New in Zulip 10.0 (feature level 310). Previously, this
      permission was controlled by the enum `move_messages_between_streams_policy`.
      Values were 1=Members, 2=Admins, 3=Full members, 4=Moderators, 6=Nobody.
      
      In Zulip 7.0 (feature level 159), `Nobody` was added as an option to
      `move_messages_between_streams_policy` enum.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_move_messages_between_topics_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to move messages from one topic to another
      within a channel in the organization.
      
      **Changes**: New in Zulip 10.0 (feature level 316). Previously, this
      permission was controlled by the enum `edit_topic_policy`. Values were
      1=Members, 2=Admins, 3=Full members, 4=Moderators, 5=Everyone, 6=Nobody.
      
      In Zulip 7.0 (feature level 159), `Nobody` was added as an option to
      `edit_topic_policy` enum.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_can_create_groups` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining
      the set of users who have permission to create user
      groups in this organization.
      
      **Changes**: New in Zulip 10.0 (feature level 299). Previously
      `realm_user_group_edit_policy` field used to control the
      permission to create user groups.
      
  
  - `realm_can_create_bots_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining
      the set of users who have permission to create all types of bot users
      in the organization. See also `can_create_write_only_bots_group`.
      
      **Changes**: New in Zulip 10.0 (feature level 344). Previously, this
      permission was controlled by the enum `bot_creation_policy`. Values
      were 1=Members, 2=Generic bots limited to administrators, 3=Administrators.
      
  
  - `realm_can_create_write_only_bots_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining
      the set of users who have permission to create bot users that
      can only send messages in the organization, i.e. incoming webhooks,
      in addition to the users who are present in `can_create_bots_group`.
      
      **Changes**: New in Zulip 10.0 (feature level 344). Previously, this
      permission was controlled by the enum `bot_creation_policy`. Values
      were 1=Members, 2=Generic bots limited to administrators, 3=Administrators.
      
  
  - `realm_can_manage_all_groups` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values)
      defining the set of users who have permission to
      administer all existing groups in this organization.
      
      **Changes**: Prior to Zulip 10.0 (feature level 305), only users who
      were a member of the group or had the moderator role or above could
      exercise the permission on a given group.
      
      New in Zulip 10.0 (feature level 299). Previously the
      `user_group_edit_policy` field controlled the permission
      to manage user groups. Valid values were as follows:
      
      - 1 = All members can create and edit user groups
      - 2 = Only organization administrators can create and edit
        user groups
      - 3 = Only [full members][calc-full-member] can create and
        edit user groups.
      - 4 = Only organization administrators and moderators can
        create and edit user groups.
      
      [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
      
  
  - `realm_can_manage_billing_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to manage plans and billing in the organization.
      
      **Changes**: New in Zulip 10.0 (feature level 363). Previously, only owners
      and users with `is_billing_admin` property set to `true` were allowed to
      manage plans and billing.
      
  
  - `realm_can_create_public_channel_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining
      the set of users who have permission to create public
      channels in this organization.
      
      **Changes**: New in Zulip 9.0 (feature level 264). Previously
      `realm_create_public_stream_policy` field used to control the
      permission to create public channels.
      
  
  - `realm_can_create_private_channel_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining
      the set of users who have permission to create private
      channels in this organization.
      
      **Changes**: New in Zulip 9.0 (feature level 266). Previously
      `realm_create_private_stream_policy` field used to control the
      permission to create private channels.
      
  
  - `realm_can_create_web_public_channel_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining
      the set of users who have permission to create web-public
      channels in this organization.
      
      Has no effect and should not be displayed in settings UI
      unless the Zulip server has the `WEB_PUBLIC_STREAMS_ENABLED`
      server-level setting enabled and the organization has enabled
      the `enable_spectator_access` realm setting.
      
      **Changes**: New in Zulip 10.0 (feature level 280). Previously
      `realm_create_web_public_stream_policy` field used to control
      the permission to create web-public channels.
      
  
  - `realm_can_resolve_topics_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining
      the set of users who have permission to [resolve topics](/help/resolve-a-topic)
      in the organization.
      
      **Changes**: New in Zulip 10.0 (feature level 367). Previously, permission
      to resolve topics was controlled by the more general
      `can_move_messages_between_topics_group permission for moving messages`.
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_create_public_stream_policy` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    A deprecated representation of a superset of the users who
    have permission to create public channels in the organization,
    available for backwards-compatibility. Clients should use
    `can_create_public_channel_group` instead.
    
    It is an enum with the following possible values, corresponding
    to roles/system groups:
    
    - 1 = Members only
    - 2 = Admins only
    - 3 = [Full members][calc-full-member] only
    - 4 = Admins and moderators only
    
    **Changes**: Deprecated in Zulip 9.0 (feature level 264) and
    replaced by `realm_can_create_public_channel_group`, which
    supports finer resolution of configurations, resulting in this
    property being inaccurate following that transition.
    
    Before Zulip 5.0 (feature level 102), permission to create
    channels was controlled by the `realm_create_stream_policy` setting.
    
    [permission-level]: /api/roles-and-permissions#permission-levels
    [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
    
    
    deprecated: true
  
  - `realm_create_private_stream_policy` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    A deprecated representation of a superset of the users who
    have permission to create private channels in the organization,
    available for backwards-compatibility. Clients should use
    `can_create_private_channel_group` instead.
    
    It is an enum with the following possible values, corresponding
    to roles/system groups:
    
    - 1 = Members only
    - 2 = Admins only
    - 3 = [Full members][calc-full-member] only
    - 4 = Admins and moderators only
    
    **Changes**: Deprecated in Zulip 9.0 (feature level 266) and
    replaced by `realm_can_create_private_channel_group`, which
    supports finer resolution of configurations, resulting in this
    property being inaccurate following that transition.
    
    **Changes**: Before Zulip 5.0 (feature level 102), permission to
    create channels was controlled by the `realm_create_stream_policy` setting.
    
    [permission-level]: /api/roles-and-permissions#permission-levels
    [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
    
    
    deprecated: true
  
  - `realm_create_web_public_stream_policy` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    A deprecated representation of a superset of the users who
    have permission to create web-public channels in the
    organization, available for backwards-compatibility. Clients
    should use `can_create_web_public_channel_group` instead.
    
    It is an enum with the following possible values, corresponding
    to roles/system groups:
    
    - 2 = Admins only
    - 4 = Admins and moderators only
    - 6 = Nobody
    - 7 = Owners only
    
    **Changes**: Deprecated in Zulip 10.0 (feature level 280) and
    replaced by `realm_can_create_web_public_channel_group`, which
    supports finer resolution of configurations, resulting in this
    property being inaccurate following that transition.
    
    **Changes**: Added in Zulip 5.0 (feature level 103).
    
    [permission-level]: /api/roles-and-permissions#permission-levels
    
    
    deprecated: true
  
  - `realm_wildcard_mention_policy` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    A deprecated representation of a superset of the users who
    have permission to use wildcard mentions in large channels,
    available for backwards-compatibility. Clients should use
    `can_mention_many_users_group` instead.
    
    It is an enum with the following possible values, corresponding
    to roles/system groups:
    
    - 1 = Any user can use wildcard mentions in large channels.
    - 2 = Only members can use wildcard mentions in large channels.
    - 3 = Only [full members][calc-full-member] can use wildcard mentions in large channels.
    - 5 = Only organization administrators can use wildcard mentions in large channels.
    - 6 = Nobody can use wildcard mentions in large channels.
    - 7 = Only organization administrators and moderators can use wildcard mentions in large channels.
    
    All users will receive a warning/reminder when using
    mentions in large channels, even when permitted to do so.
    
    **Changes**: Deprecated in Zulip 10.0 (feature level 352) and
    replaced by `realm_can_mention_many_users_group`, which
    supports finer resolution of configurations, resulting in this
    property being inaccurate following that transition.
    
    Channel administrators option removed in Zulip 6.0 (feature level 133).
    
    Moderators option added in Zulip 4.0 (feature level 62).
    
    New in Zulip 4.0 (feature level 33).
    
    [permission-level]: /api/roles-and-permissions#permission-levels
    [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
    
    
    deprecated: true
  
  - `realm_default_language` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The [organization language][org-lang] for automated messages and invitation emails.
    
    [org-lang]: /help/configure-organization-language
    
  
  - `realm_welcome_message_custom_text` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    This organization's configured custom message for Welcome Bot
    to send to new user accounts, in Zulip Markdown format.
    
    **Changes**: New in Zulip 11.0 (feature level 416).
    
  
  - `realm_description` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The description of the organization, used on login and registration pages.
    
  
  - `realm_digest_emails_enabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the organization has enabled [weekly digest emails](/help/digest-emails).
    
  
  - `realm_disallow_disposable_email_addresses` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the organization disallows disposable email
    addresses.
    
  
  - `realm_email_changes_disabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether users are allowed to change their own email address in this
    organization. This is typically disabled for organizations that
    synchronize accounts from LDAP or a similar corporate database.
    
  
  - `realm_invite_required` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether an invitation is required to join this organization.
    
  
  - `realm_create_multiuse_invite_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the
      set of users who are allowed to create [reusable invitation
      links](/help/invite-new-users#create-a-reusable-invitation-link)
      to the organization.
      
      **Changes**: Prior to Zulip 10.0 (feature level 314), this value used
      to be of type integer and did not accept anonymous user groups.
      
      New in Zulip 8.0 (feature level 209).
      
  
  - `realm_media_preview_size` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The organization's policy for the size of image and video
    thumbnails in messages, expressed as a percentage of the
    default height. Currently, only certain values are permitted.
    
    - `100`: 100% height (the default).
    - `150`: 150% height.
    - `200`: 200% height.
    
    **Changes**: New in Zulip 12.0 (feature level 469).
    
    
    enum: [100,150,200]
  
  - `realm_inline_image_preview` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether this organization has been configured to enable
    [previews of linked images](/help/image-video-and-website-previews).
    
  
  - `realm_inline_url_embed_preview` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether this organization has been configured to enable
    [previews of linked websites](/help/image-video-and-website-previews).
    
  
  - `realm_topics_policy` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The organization's default policy for sending channel messages to the
    [empty "general chat" topic](/help/require-topics).
    
    - `"allow_empty_topic"`: Channel messages can be sent to the empty topic.
    - `"disable_empty_topic"`: Channel messages cannot be sent to the empty topic.
    
    **Changes**: New in Zulip 11.0 (feature level 392). Previously, this was
    controlled by the boolean `realm_mandatory_topics` setting, which is now
    deprecated.
    
    
    enum: ["allow_empty_topic","disable_empty_topic"]
  
  - `realm_mandatory_topics` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether [topics are required](/help/require-topics) for messages in this
    organization.
    
    **Changes**: Deprecated in Zulip 11.0 (feature level 392). This is now
    controlled by the realm `topics_policy` setting.
    
    
    deprecated: true
  
  - `realm_message_retention_days` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The default [message retention policy](/help/message-retention-policy)
    for this organization. It can have one special value:
    
    - `-1` denoting that the messages will be retained forever for this realm, by default.
    
    **Changes**: Prior to Zulip 3.0 (feature level 22), no limit was
    encoded as `null` instead of `-1`. Clients can correctly handle all
    server versions by treating both `-1` and `null` as indicating
    unlimited message retention.
    
  
  - `realm_name` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The name of the organization, used in login pages etc.
    
  
  - `realm_require_e2ee_push_notifications` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether this realm is configured to disallow sending mobile
    push notifications through the legacy mobile push
    notifications APIs. The new API uses end-to-end encryption
    to protect message content and metadata from being
    accessible to the push bouncer service, APNs, and FCM.
    Clients that support the new E2EE API will use it
    automatically regardless of this setting.
    
    If `true`, legacy mobile push notifications will not be
    sent. Only updated version of clients (which support E2EE
    push notifications) will receive push notifications.
    
    **Changes**: In Zulip 12.1 (feature levels 500-501, and 504+), this
    setting now completely disables legacy push notifications
    rather than sending them with redacted content.
    
    New in Zulip 11.0 (feature level 409). Previously,
    this behavior was available only via the
    `PUSH_NOTIFICATION_REDACT_CONTENT` global server setting.
    
  
  - `realm_require_unique_names` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Indicates whether the organization is configured to require users
    to have unique full names. If true, the server will reject attempts
    to create a new user, or change the name of an existing user, where
    doing so would lead to two users whose names are identical modulo
    case and unicode normalization.
    
    **Changes**: New in Zulip 9.0 (feature level 246). Previously, the Zulip
    server could not be configured to enforce unique names.
    
  
  - `realm_name_changes_disabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Indicates whether users are
    [allowed to change](/help/restrict-name-and-email-changes) their name
    via the Zulip UI in this organization. Typically disabled
    in organizations syncing this type of account information from
    an external user database like LDAP.
    
  
  - `realm_avatar_changes_disabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Indicates whether users are
    [allowed to change](/help/restrict-name-and-email-changes) their avatar
    via the Zulip UI in this organization. Typically disabled
    in organizations syncing this type of account information from
    an external user database like LDAP.
    
  
  - `realm_emails_restricted_to_domains` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether [new users joining](/help/restrict-account-creation#configuring-email-domain-restrictions)
    this organization are required to have an email
    address in one of the `realm_domains` configured for the organization.
    
  
  - `realm_send_channel_events_messages` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Indicates whether channel event messages are sent in this organization.
    
    **Changes**: New in Zulip 12.0 (feature level 434). Previously,
    channel events were sent unconditionally.
    
  
  - `realm_send_welcome_emails` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether or not this organization is configured to send the standard Zulip
    [welcome emails](/help/disable-welcome-emails) to new users joining the organization.
    
  
  - `realm_message_content_allowed_in_email_notifications` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether notification emails in this organization are allowed to
    contain Zulip the message content, or simply indicate that a new
    message was sent.
    
  
  - `realm_enable_spectator_access` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether web-public channels and related anonymous access APIs/features
    are enabled in this organization.
    
    Can only be enabled if the `WEB_PUBLIC_STREAMS_ENABLED`
    [server setting][server-settings] is enabled on the Zulip
    server. See also the `can_create_web_public_channel_group` realm
    setting.
    
    **Changes**: New in Zulip 5.0 (feature level 109).
    
    [server-settings]: https://zulip.readthedocs.io/en/stable/production/settings.html
    
  
  - `realm_want_advertise_in_communities_directory` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the organization has given permission to be advertised in the
    Zulip [communities directory](/help/communities-directory).
    
    Useful only to clients supporting changing this setting for the
    organization.
    
    Giving permission via this setting does not guarantee that an
    organization will be listed in the Zulip communities directory.
    
    **Changes**: New in Zulip 6.0 (feature level 129).
    
  
  - `realm_video_chat_provider` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The configured [video call provider](/help/configure-call-provider) for the
    organization.
    
    - 0 = None
    - 1 = Jitsi Meet
    - 3 = Zoom (User OAuth integration)
    - 4 = BigBlueButton
    - 5 = Zoom (Server to Server OAuth integration)
    - 6 = Constructor Groups
    - 7 = Nextcloud Talk
    - 8 = Webex (User OAuth integration)
    - 9 = Google Meet (User OAuth integration)
    
    Note that only one of the [Zoom integrations][zoom-video-calls] can
    be configured on a Zulip server.
    
    **Changes**: In Zulip 13.0 (feature level 514), added the
    Google Meet option.
    
    In Zulip 12.0 (feature level 493), added the
    Webex OAuth option.
    
    In Zulip 12.0 (feature level 465), added the
    Nextcloud Talk option.
    
    In Zulip 12.0 (feature level 460), added the
    Constructor Groups option.
    
    In Zulip 10.0 (feature level 353), added the Zoom Server
    to Server OAuth option.
    
    In Zulip 3.0 (feature level 1), added the None option
    to disable video call UI.
    
    [zoom-video-calls]: https://zulip.readthedocs.io/en/latest/production/video-calls.html#zoom
    
  
  - `realm_jitsi_server_url` (optional)
    Type: string; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL of the custom Jitsi Meet server configured in this organization's
    settings.
    
    `null`, the default, means that the organization is using the server-level
    configuration, `server_jitsi_server_url`. A correct client supporting only
    the modern API should use `realm_jitsi_server_url ?? server_jitsi_server_url`
    to create calls.
    
    **Changes**: New in Zulip 8.0 (feature level 212). Previously, this was only
    available as a server-level configuration, which was available via the
    `jitsi_server_url` field.
    
  
  - `realm_gif_rating_policy` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    Maximum rating of the GIFs that will be retrieved by the
    GIPHY and Tenor integrations in this organization.
    
    **Changes**: Before Zulip 12.0 (feature level 453), this was called
    `realm_giphy_rating`.
    
    **Changes**: Before Zulip 12.0 (feature level 442), this was only used by
    the Giphy integration.
    
    New in Zulip 4.0 (feature level 55).
    
  
  - `realm_waiting_period_threshold` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    Members whose accounts have been created at least this many days ago
    will be treated as [full members][calc-full-member]
    for the purpose of settings that restrict access to new members.
    
    [calc-full-member]: /api/roles-and-permissions#determining-if-a-user-is-a-full-member
    
  
  - `realm_digest_weekday` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The day of the week when the organization will send
    its weekly digest email to inactive users.
    
  
  - `realm_direct_message_initiator_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to start a new direct message conversation
      involving other non-bot users. Users who are outside this group and attempt
      to send the first direct message to a given collection of recipient users
      will receive an error, unless all other recipients are bots or the sender.
      
      **Changes**: New in Zulip 9.0 (feature level 270).
      
      Previously, access to send direct messages was controlled by the
      `private_message_policy` realm setting, which supported values of
      1 (enabled) and 2 (disabled).
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_direct_message_permission_group` (optional)
    Type: any & integer | object
    
    allOf:
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who have permission to fully use direct messages. Users outside
      this group can only send direct messages to conversations where all the
      recipients are in this group, are bots, or are the sender, ensuring that
      every direct message conversation will be visible to at least one user in
      this group.
      
      **Changes**: New in Zulip 9.0 (feature level 270).
      
      Previously, access to send direct messages was controlled by the
      `private_message_policy` realm setting, which supported values of
      1 (enabled) and 2 (disabled).
      
    
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
  
  - `realm_default_code_block_language` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The default pygments language code to be used for code blocks in this
    organization. If an empty string, no default has been set.
    
    **Changes**: Prior to Zulip 8.0 (feature level 195), a server bug meant
    that both `null` and an empty string could represent that no default was
    set for this realm setting. Clients supporting older server versions
    should treat either value (`null` or `""`) as no default being set.
    
  
  - `realm_message_content_delete_limit_seconds` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    Messages sent more than this many seconds ago cannot be deleted
    with this organization's
    [message deletion policy](/help/restrict-message-editing-and-deletion).
    
    Will not be 0. A `null` value means no limit: messages can be deleted
    regardless of how long ago they were sent.
    
    **Changes**: No limit was represented using the
    special value `0` before Zulip 5.0 (feature level 100).
    
  
  - `realm_authentication_methods` (optional)
    Type: object
    
    Present if `realm` is present in `fetch_event_types`.
    
    Dictionary of authentication method keys mapped to dictionaries that
    describe the properties of the named authentication method for the
    organization - its enabled status and availability for use by the
    organization.
    
    Clients should use this to implement server-settings UI to change which
    methods are enabled for the organization. For authentication UI itself,
    clients should use the pre-authentication metadata returned by
    [`GET /server_settings`](/api/get-server-settings).
    
    **Changes**: In Zulip 9.0 (feature level 241), the values in this
    dictionary were changed. Previously, the values were a simple boolean
    indicating whether the backend is enabled or not.
    
    
    Additional properties: 
      Reference: [RealmAuthenticationMethod](/api/models/realmauthenticationmethod.md); Type: RealmAuthenticationMethod
      
      Dictionary describing the properties of an authentication method for the
      organization - its enabled status and availability for use by the
      organization.
      
  
  - `realm_allow_message_editing` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether this organization's [message edit policy][config-message-editing]
    allows editing the content of messages.
    
    See [`PATCH /messages/{message_id}`](/api/update-message) for details and
    history of how message editing permissions work.
    
    [config-message-editing]: /help/restrict-message-editing-and-deletion
    
  
  - `realm_message_content_edit_limit_seconds` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    Messages sent more than this many seconds ago cannot be edited
    with this organization's
    [message edit policy](/help/restrict-message-editing-and-deletion).
    
    Will not be `0`. A `null` value means no limit, so messages can be edited
    regardless of how long ago they were sent.
    
    See [`PATCH /messages/{message_id}`](/api/update-message) for details and
    history of how message editing permissions work.
    
    **Changes**: Before Zulip 6.0 (feature level 138), no limit was
    represented using the special value `0`.
    
  
  - `realm_move_messages_within_stream_limit_seconds` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    Messages sent more than this many seconds ago cannot be moved within a
    channel to another topic by users who have permission to do so based on this
    organization's [topic edit policy](/help/restrict-moving-messages). This
    setting does not affect moderators and administrators.
    
    Will not be `0`. A `null` value means no limit, so message topics can be
    edited regardless of how long ago they were sent.
    
    See [`PATCH /messages/{message_id}`](/api/update-message) for details and
    history of how message editing permissions work.
    
    **Changes**: New in Zulip 7.0 (feature level 162). Previously, this time
    limit was always 72 hours for users who were not administrators or
    moderators.
    
  
  - `realm_move_messages_between_streams_limit_seconds` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    Messages sent more than this many seconds ago cannot be moved between
    channels by users who have permission to do so based on this organization's
    [message move policy](/help/restrict-moving-messages). This setting does
    not affect moderators and administrators.
    
    Will not be `0`. A `null` value means no limit, so messages can be moved
    regardless of how long ago they were sent.
    
    See [`PATCH /messages/{message_id}`](/api/update-message) for details and
    history of how message editing permissions work.
    
    **Changes**: New in Zulip 7.0 (feature level 162). Previously, there was
    no time limit for moving messages between channels for users with permission
    to do so.
    
  
  - `realm_enable_read_receipts` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether read receipts is enabled in the organization or not.
    
    If disabled, read receipt data will be unavailable to clients, regardless
    of individual users' personal read receipt settings. See also the
    `send_read_receipts` setting within `realm_user_settings_defaults`.
    
    **Changes**: New in Zulip 6.0 (feature level 137).
    
  
  - `realm_icon_url` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL of the organization's [profile icon](/help/create-your-organization-profile).
    
  
  - `realm_icon_source` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    String indicating whether the organization's
    [profile icon](/help/create-your-organization-profile) was uploaded
    by a user or is the default. Useful for UI allowing editing the organization's icon.
    
    - "G" means generated by Gravatar (the default).
    - "U" means uploaded by an organization administrator.
    
  
  - `realm_workplace_users_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the set of
      users who will be considered as workplace users for billing.
      
      **Changes**: New in Zulip 12.0 (feature level 477).
      
  
  - `max_icon_file_size_mib` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum file size allowed for the organization's
    icon. Useful for UI allowing editing the organization's icon.
    
    **Changes**: New in Zulip 5.0 (feature level 72). Previously,
    this was called `max_icon_file_size`.
    
  
  - `realm_logo_url` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL of the organization's wide logo configured in the
    [organization profile](/help/create-your-organization-profile).
    
  
  - `realm_logo_source` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    String indicating whether the organization's
    [profile wide logo](/help/create-your-organization-profile) was uploaded
    by a user or is the default. Useful for UI allowing editing the
    organization's wide logo.
    
    - "D" means the logo is the default Zulip logo.
    - "U" means uploaded by an organization administrator.
    
  
  - `realm_night_logo_url` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL of the organization's dark theme wide-format logo configured in the
    [organization profile](/help/create-your-organization-profile).
    
  
  - `realm_night_logo_source` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    String indicating whether the organization's dark theme
    [profile wide logo](/help/create-your-organization-profile) was uploaded
    by a user or is the default. Useful for UI allowing editing the
    organization's wide logo.
    
    - "D" means the logo is the default Zulip logo.
    - "U" means uploaded by an organization administrator.
    
  
  - `max_logo_file_size_mib` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum file size allowed for the uploaded organization logos.
    
    **Changes**: New in Zulip 5.0 (feature level 72). Previously,
    this was called `max_logo_file_size`.
    
  
  - `realm_bot_domain` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The fake email domain that will be used for new bots created this
    organization. Useful for UI for creating bots.
    
  
  - `realm_uri` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL for the organization. Alias of `realm_url`.
    
    **Changes**: Deprecated in Zulip 9.0 (feature level 257). The term
    "URI" is deprecated in [web standards](https://url.spec.whatwg.org/#goals).
    
    
    deprecated: true
  
  - `realm_url` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL for the organization.
    
    **Changes**: New in Zulip 9.0 (feature level 257), replacing the
    deprecated `realm_uri`.
    
  
  - `realm_uuid` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    A unique identifier for the organization, expected to be stable
    even if the organization migrates between hosting environments.
    
    Used as the salt for Jdenticon avatars; Clients that prefer to compute
    Jdenticon avatars may use `{realm_uuid}:{user_id}` as the Jdenticon key.
    
    **Changes**: New in Zulip 12.0 (feature level 466).
    
  
  - `realm_available_video_chat_providers` (optional)
    Type: object
    
    Present if `realm` is present in `fetch_event_types`.
    
    Dictionary where each entry describes a supported [video call
    provider](/help/configure-call-provider) that is configured on this
    server and could be selected by an organization administrator.
    
    Useful for administrative settings UI that allows changing the realm
    setting `video_chat_provider`.
    
    
    Additional properties: 
      Type: object
      
      `{provider_name}`: Dictionary containing the details of the
      video call provider with the name of the chat provider as
      the key.
      
      
      - `name` (optional)
        Type: string
        
        The name of the video call provider.
        
      
      - `id` (optional)
        Type: integer
        
        The ID of the video call provider.
        
      
      Additional properties: false
  
  - `realm_presence_disabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether online presence of other users is shown in this
    organization.
    
  
  - `settings_send_digest_emails` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether this Zulip server is configured to allow organizations to
    enable [digest emails](/help/digest-emails).
    
    Relevant for administrative settings UI that can change the digest
    email settings.
    
  
  - `realm_email_auth_enabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the organization has enabled Zulip's default email and password
    authentication feature. Determines whether Zulip stores a password
    for the user and clients should offer any UI for changing the user's
    Zulip password.
    
  
  - `realm_password_auth_enabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the organization allows any sort of password-based
    authentication (whether via EmailAuthBackend or LDAP passwords).
    
    Determines whether a client might ever need to display a password prompt
    (clients will primarily look at this attribute in [server_settings](/api/get-server-settings)
    before presenting a login page).
    
  
  - `realm_push_notifications_enabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether push notifications are enabled for this organization. Typically
    `true` for Zulip Cloud and self-hosted realms that have a valid
    registration for the [Mobile push notifications
    service](https://zulip.readthedocs.io/en/latest/production/mobile-push-notifications.html),
    and `false` for self-hosted servers that do not.
    
    **Changes**: Before Zulip 8.0 (feature level 231), this incorrectly was
    `true` for servers that were partly configured to use the Mobile Push
    Notifications Service but not properly registered.
    
  
  - `realm_push_notifications_enabled_end_timestamp` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    If the server expects the realm's push notifications access to end at a
    definite time in the future, the UNIX timestamp (UTC) at which this is
    expected to happen. Mobile clients should use this field to display warnings
    to users when the indicated timestamp is near.
    
    **Changes**: New in Zulip 8.0 (feature level 231).
    
  
  - `realm_upload_quota_mib` (optional)
    Type: integer; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    The total quota for uploaded files in this organization.
    
    Clients are not responsible for checking this quota; it is included
    in the API only for display purposes.
    
    If `null`, there is no limit.
    
    **Changes**: Before Zulip 9.0 (feature level 251), this field
    was incorrectly measured in bytes, not MiB.
    
    New in Zulip 5.0 (feature level 72). Previously,
    this was called `realm_upload_quota`.
    
  
  - `realm_org_type` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The [organization type](/help/organization-type) for the realm.
    Useful only to clients supporting changing this setting for the
    organization, or clients implementing onboarding content or
    other features that varies with organization type.
    
    - 0 = Unspecified
    - 10 = Business
    - 20 = Open-source project
    - 30 = Education (non-profit)
    - 35 = Education (for-profit)
    - 40 = Research
    - 50 = Event or conference
    - 60 = Non-profit (registered)
    - 70 = Government
    - 80 = Political group
    - 90 = Community
    - 100 = Personal
    - 1000 = Other
    
    **Changes**: New in Zulip 6.0 (feature level 128).
    
  
  - `realm_owner_full_content_access` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the organization's security model allows owners to access
    all private content in this organization.
    
    Note that this security model configuration can only be changed
    via a command-line management command.
    
    **Changes**: New in Zulip 12.0 (feature level 438).
    
  
  - `realm_plan_type` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The plan type of the organization.
    
    - 1 = Self-hosted organization (SELF_HOSTED)
    - 2 = Zulip Cloud free plan (LIMITED)
    - 3 = Zulip Cloud Standard plan (STANDARD)
    - 4 = Zulip Cloud Standard plan, sponsored for free (STANDARD_FREE)
    
  
  - `realm_enable_guest_user_dm_warning` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether clients should show a warning when a user is composing
    a DM to a guest user in this organization.
    
    **Changes**: New in Zulip 10.0 (feature level 348).
    
  
  - `realm_enable_guest_user_indicator` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether clients should display "(guest)" after the names of
    guest users to prominently highlight their status.
    
    **Changes**: New in Zulip 8.0 (feature level 216).
    
  
  - `realm_can_access_all_users_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the
      set of users who are allowed to access all users in the
      organization.
      
      **Changes**: Prior to Zulip 10.0 (feature level 314), this value used
      to be of type integer and did not accept anonymous user groups.
      
      New in Zulip 8.0 (feature level 225).
      
  
  - `realm_can_summarize_topics_group` (optional)
    Type: integer | object & any
    
    allOf:
      Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
    
      Type: any
      
      Present if `realm` is present in `fetch_event_types`.
      
      A [group-setting value](/api/group-setting-values) defining the
      set of users who are allowed to use AI summarization.
      
      **Changes**: New in Zulip 10.0 (feature level 350).
      
  
  - `zulip_plan_is_not_limited` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the organization is using a limited (Zulip Cloud Free) plan.
    
  
  - `upgrade_text_for_wide_organization_logo` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    Text to use when displaying UI for wide organization logos, a feature
    that is currently not available on the Zulip Cloud Free plan.
    
    Useful only for clients supporting administrative UI for uploading
    a new wide organization logo to brand the organization.
    
  
  - `realm_default_external_accounts` (optional)
    Type: object
    
    Present if `realm` is present in `fetch_event_types`.
    
    Dictionary where each entry describes a default external
    account type that can be configured with Zulip's [custom
    profile fields feature](/help/custom-profile-fields).
    
    **Changes**: New in Zulip 2.1.0.
    
    
    Additional properties: 
      Type: object
      
      `{site_name}`: Dictionary containing the details of the
      default external account provider with the name of the
      website as the key.
      
      
      - `name` (optional)
        Type: string
        
        The name of the external account provider
        
      
      - `text` (optional)
        Type: string
        
        The text describing the external account.
        
      
      - `hint` (optional)
        Type: string
        
        The help text to be displayed for the
        custom profile field in user-facing
        settings UI for configuring custom
        profile fields for this account.
        
      
      - `url_pattern` (optional)
        Type: string
        
        The regex pattern of the URL of a profile page
        on the external site.
        
      
      Additional properties: false
  
  - `realm_default_avatar_source` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The avatar data source type for new users.
    
    - "G" = Hosted by Gravatar
    - "J" = Generated using Jdenticon
    
    Note that "U" is not a supported value here, since there is
    no such thing as a "default" user-uploaded avatar.
    
    **Changes**: New in Zulip 12.0 (feature level 456).
    
  
  - `jitsi_server_url` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The base URL to be used to create Jitsi video calls. Equals
    `realm_jitsi_server_url ?? server_jitsi_server_url`.
    
    **Changes**: Deprecated in Zulip 8.0 (feature level 212) and will
    eventually be removed. Previously, the Jitsi server to use was not
    configurable on a per-realm basis, and this field contained the server's
    configured Jitsi server. (Which is now provided as
    `server_jitsi_server_url`). Clients supporting older versions should fall
    back to this field when creating calls: using `realm_jitsi_server_url ??
    server_jitsi_server_url` with newer servers and using `jitsi_server_url`
    with servers below feature level 212.
    
    
    deprecated: true
  
  - `development_environment` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether this Zulip server is a development environment. Used
    to control certain features or UI (such as error popups)
    that should only apply when connected to a Zulip development
    environment.
    
  
  - `server_generation` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    A timestamp indicating when the process hosting this
    event queue was started. Clients will likely only find
    this value useful for inclusion in detailed error reports.
    
  
  - `password_min_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    This Zulip server's configured minimum required length for passwords.
    Necessary for password change UI to show whether the password
    will be accepted.
    
  
  - `password_max_length` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    This Zulip server's configured maximum length for passwords.
    Necessary for password change UI to show whether the password
    will be accepted.
    
    **Changes**: New in Zulip 10.0 (feature level 338).
    
  
  - `password_min_guesses` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    This Zulip server's configured minimum `zxcvbn` minimum guesses.
    Necessary for password change UI to show whether the password
    will be accepted.
    
  
  - `gif_rating_policy_options` (optional)
    Type: object
    
    Present if `realm` is present in `fetch_event_types`.
    
    Dictionary where each entry describes a valid rating configuration
    that is available on this server and could be selected by an
    organization administrator.
    
    Useful for administrative settings UI that allows changing the
    allowed rating of GIFs.
    
    **Changes**: Before Zulip 12.0 (feature level 453), this was
    called `gif_rating_options`.
    
    **Changes**: Before Zulip 12.0 (feature level 442), this was called
    `giphy_rating_options` and only supported the original GIPHY gif picker
    integration.
    
    `giphy_rating_options` was new in Zulip 4.0 (feature level 55).
    
    
    Additional properties: 
      Type: object
      
      `{rating_name}`: Dictionary containing the details of the
      rating with the name of the rating as
      the key.
      
      
      - `name` (optional)
        Type: string
        
        The description of the rating option.
        
      
      - `id` (optional)
        Type: integer
        
        The ID of the rating option.
        
      
      Additional properties: false
  
  - `max_file_upload_size_mib` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum file size that can be uploaded to this Zulip organization.
    
  
  - `max_avatar_file_size_mib` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The maximum avatar size that can be uploaded to this Zulip server.
    
  
  - `server_inline_image_preview` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the server is configured with support for inline image previews.
    Clients containing administrative UI for changing
    `realm_inline_image_preview` should consult this field before offering
    that feature.
    
  
  - `server_inline_url_embed_preview` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the server is configured with support for inline URL previews.
    Clients containing administrative UI for changing
    `realm_inline_url_embed_preview` should consult this field before offering
    that feature.
    
  
  - `server_thumbnail_formats` (optional)
    Type: Array<object>
    
    Present if `realm` is present in `fetch_event_types`.
    
    A list describing the image formats that uploaded
    images will be thumbnailed into. Any image with a
    source starting with `/user_uploads/thumbnail/` can
    have its last path component replaced with any of the
    names contained in this list, to obtain the desired
    thumbnail size.
    
    See [Images in Markdown messages](/api/message-formatting#images)
    for details of how Zulip renders images, and how
    clients should handle them.
    
    **Changes**: New in Zulip 9.0 (feature level 273).
    
    
    Items:
      Type: object
      
      - `name` (optional)
        Type: string
        
        The file path component of the thumbnail format.
        
      
      - `max_width` (optional)
        Type: integer
        
        The maximum width of this format.
        
      
      - `max_height` (optional)
        Type: integer
        
        The maximum height of this format.
        
      
      - `format` (optional)
        Type: string
        
        The extension of this format.
        
      
      - `animated` (optional)
        Type: boolean
        
        If this file format is animated. These formats
        are only generated for uploaded images which
        themselves are animated.
        
      
      Additional properties: false
  
  - `server_avatar_changes_disabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the server allows avatar changes. Similar to
    `realm_avatar_changes_disabled` but based on the `AVATAR_CHANGES_DISABLED`
    Zulip server level setting.
    
  
  - `server_name_changes_disabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the server allows name changes. Similar to
    `realm_name_changes_disabled` but based on the `NAME_CHANGES_DISABLED`
    Zulip server level setting.
    
  
  - `server_needs_upgrade` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether the server is running an old version based on the Zulip
    [server release lifecycle](https://zulip.readthedocs.io/en/latest/overview/release-lifecycle.html#upgrade-nag),
    such that the web app will display to the current user a prominent warning.
    
    **Changes**: New in Zulip 5.0 (feature level 74).
    
  
  - `server_web_public_streams_enabled` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    The value of the `WEB_PUBLIC_STREAMS_ENABLED` Zulip server level
    setting. A server that has disabled this setting intends to not offer [web
    public channels](/help/public-access-option) to realms it hosts. (Zulip Cloud
    defaults to `true`; self-hosted servers default to `false`).
    
    Clients should use this to determine whether to offer UI for the
    realm-level setting for enabling web-public channels
    (`realm_enable_spectator_access`).
    
    **Changes**: New in Zulip 5.0 (feature level 110).
    
  
  - `server_emoji_data_url` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL to a JSON file that describes which emoji names map to which
    emoji codes, for all Unicode emoji this Zulip server accepts.
    
    The data at the given URL is a JSON object with one property, `code_to_names`.
    The value of that property is a JSON object where each key is an
    [emoji code](/api/add-reaction#parameter-emoji_code) for an available
    Unicode emoji, and each value is the corresponding
    [emoji names](/api/add-reaction#parameter-emoji_name) for this emoji,
    with the canonical name for the emoji always appearing first.
    
    The HTTP response at that URL will have appropriate HTTP caching headers, such
    any HTTP implementation should get a cached version if emoji haven't changed
    since the last request.
    
    **Changes**: New in Zulip 6.0 (feature level 140).
    
  
  - `server_google_meet_app_internal` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`.
    
    Whether a configured Google Meet video call integration should be
    considered to have an internal, workspace-restricted audience.
    
    Clients should use this to warn users that the video call feature
    is restricted to a particular Google Workspace before starting the
    Google OAuth flow for the Google Meet video call integration.
    
    **Changes**: New in Zulip 13.0 (feature level 514).
    
  
  - `server_jitsi_server_url` (optional)
    Type: string; nullable
    
    Present if `realm` is present in `fetch_event_types`.
    
    The URL of the Jitsi server that the Zulip server is configured to use by
    default; the organization-level setting `realm_jitsi_server_url` takes
    precedence over this setting when both are set.
    
    **Changes**: New in Zulip 8.0 (feature level 212). Previously, this value
    was available as the now-deprecated `jitsi_server_url`.
    
  
  - `server_can_summarize_topics` (optional)
    Type: boolean
    
    Present if `realm` is present in `fetch_event_types`
    
    Whether topic summarization is enabled in the server or
    not depending upon whether `TOPIC_SUMMARIZATION_MODEL`
    is set or not.
    
    **Changes**: New in Zulip 10.0 (feature level 350).
    
  
  - `event_queue_longpoll_timeout_seconds` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    Recommended client-side HTTP request timeout for [`GET /events`](/api/get-events) calls.
    This is guaranteed to be somewhat greater than the heartbeat timeout. It is important
    that clients respect this parameter, so that increases in the heartbeat timeout do not
    break clients.
    
    **Changes**: New in Zulip 5.0 (feature level 74). Previously,
    this was hardcoded to 90 seconds, and clients should use that as a fallback
    value when interacting with servers where this field is not present.
    
  
  - `realm_billing` (optional)
    Type: object
    
    Present if `realm_billing` is present in `fetch_event_types`.
    
    A dictionary containing billing information of the organization.
    
    **Changes**: New in Zulip 10.0 (feature level 363).
    
    
    - `has_pending_sponsorship_request` (optional)
      Type: boolean
      
      Whether there is a pending sponsorship request for the organization. Note that
      this field will always be `false` if the user is not in `can_manage_billing_group`.
      
      **Changes**: New in Zulip 10.0 (feature level 363).
      
    
    Additional properties: false
  
  - `realm_moderation_request_channel_id` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The ID of the private channel to which messages flagged by users for
    moderation are sent. Moderators can use this channel to review and
    act on reported content.
    
    Will be `-1` if moderation requests are disabled.
    
    Clients should check whether moderation requests are disabled to
    determine whether to present a "report message" feature in their UI
    within a given organization.
    
    **Changes**: New in Zulip 10.0 (feature level 331). Previously,
    no "report message" feature existed in Zulip.
    
  
  - `realm_new_stream_announcements_stream_id` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The ID of the channel to which automated messages announcing the
    [creation of new channels][new-channel-announce] are sent.
    
    Will be `-1` if such automated messages are disabled.
    
    Since these automated messages are sent by the server, this field is
    primarily relevant to clients containing UI for changing it.
    
    [new-channel-announce]: /help/configure-automated-notices#new-channel-announcements
    
    **Changes**: In Zulip 9.0 (feature level 241), renamed 'realm_notifications_stream_id'
    to `realm_new_stream_announcements_stream_id`.
    
  
  - `realm_signup_announcements_stream_id` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The ID of the channel to which automated messages announcing
    that [new users have joined the organization][new-user-announce] are sent.
    
    Will be `-1` if such automated messages are disabled.
    
    Since these automated messages are sent by the server, this field is
    primarily relevant to clients containing UI for changing it.
    
    [new-user-announce]: /help/configure-automated-notices#new-user-announcements
    
    **Changes**: In Zulip 9.0 (feature level 241), renamed
    'realm_signup_notifications_stream_id' to `realm_signup_announcements_stream_id`.
    
  
  - `realm_zulip_update_announcements_stream_id` (optional)
    Type: integer
    
    Present if `realm` is present in `fetch_event_types`.
    
    The ID of the channel to which automated messages announcing
    new features or other end-user updates about the Zulip software are sent.
    
    Will be `-1` if such automated messages are disabled.
    
    Since these automated messages are sent by the server, this field is
    primarily relevant to clients containing UI for changing it.
    
    **Changes**: New in Zulip 9.0 (feature level 242).
    
  
  - `realm_empty_topic_display_name` (optional)
    Type: string
    
    Present if `realm` is present in `fetch_event_types`.
    
    Clients declaring the `empty_topic_name` client capability
    should use the value of `realm_empty_topic_display_name` to
    determine how to display the empty string topic.
    
    Clients not declaring the `empty_topic_name` client capability
    receive `realm_empty_topic_display_name` value as the topic name
    replacing empty string.
    
    **Changes**: New in Zulip 10.0 (feature level 334). Previously,
    the empty string was not a valid topic name.
    
  
  - `realm_user_settings_defaults` (optional)
    Type: object
    
    Present if `realm_user_settings_defaults` is present in `fetch_event_types`.
    
    A dictionary containing the default values of settings for new users.
    
    **Changes**: New in Zulip 5.0 (feature level 95).
    
    
    - `twenty_four_hour_time` (optional)
      Type: boolean; nullable
      
      Whether time should be [displayed in 24-hour notation](/help/change-the-time-format).
      
      A `null` value indicates that the client should use the default time
      format for the user's locale.
      
      **Changes**: Prior to Zulip 11.0 (feature level 408), `null`
      was not a valid value for this setting. Note that it was not possible
      to actually set the time format to `null` at this feature level.
      
      New in Zulip 5.0 (feature level 99). This value was previously
      available as `realm_default_twenty_four_hour_time` in the top-level
      response object (only when `realm` was present in
      `fetch_event_types`).
      
    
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
      
      In Zulip 11.0 (feature level 383), we added a new option "List of topics"
      to this setting.
      
      New in Zulip 9.0 (feature level 269). Previously, this
      was not configurable, and every user had the "Channel feed" behavior.
      
    
    - `starred_message_counts` (optional)
      Type: boolean
      
      Whether clients should display the [number of starred
      messages](/help/star-a-message#display-the-number-of-starred-messages).
      
    
    - `receives_typing_notifications` (optional)
      Type: boolean
      
      Whether the user is configured to receive typing notifications from
      other users. The server will only deliver typing notifications events
      to users who for whom this is enabled.
      
      **Changes**: New in Zulip 9.0 (feature level 253). Previously, there were
      only options to disable sending typing notifications.
      
    
    - `web_suggest_update_timezone` (optional)
      Type: boolean
      
      Whether the user should be shown an alert, offering to update their
      [profile time zone](/help/change-your-timezone), when the time displayed
      for the profile time zone differs from the current time displayed by the
      time zone configured on their device.
      
      **Changes**: New in Zulip 10.0 (feature level 329).
      
    
    - `fluid_layout_width` (optional)
      Type: boolean
      
      Whether to use the [maximum available screen width](/help/enable-full-width-display)
      for the web app's center panel (message feed, recent conversations) on wide screens.
      
    
    - `high_contrast_mode` (optional)
      Type: boolean
      
      This setting is reserved for use to control variations in Zulip's design
      to help visually impaired users.
      
    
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
      
    
    - `translate_emoticons` (optional)
      Type: boolean
      
      Whether to [translate emoticons to emoji](/help/configure-emoticon-translations)
      in messages the user sends.
      
    
    - `display_emoji_reaction_users` (optional)
      Type: boolean
      
      Whether to display the names of reacting users on a message.
      
      When enabled, clients should display the names of reacting
      users, rather than a count, for messages with few total
      reactions. The ideal cutoff may depend on the space
      available for displaying reactions; the official web
      application displays names when 3 or fewer total reactions
      are present with this setting enabled.
      
      **Changes**: New in Zulip 6.0 (feature level 125).
      
    
    - `default_language` (optional)
      Type: string
      
      What [default language](/help/change-your-language) to use for the account.
      
      This controls both the Zulip UI as well as email notifications sent to the user.
      
      The value needs to be a standard language code that the Zulip server has
      translation data for; for example, `"en"` for English or `"de"` for German.
      
    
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
      
    
    - `web_escape_navigates_to_home_view` (optional)
      Type: boolean
      
      Whether the escape key navigates to the
      [configured home view](/help/configure-home-view).
      
      **Changes**: New in Zulip 8.0 (feature level 219). Previously, this
      was called `escape_navigates_to_default_view`, which was new in Zulip
      5.0 (feature level 107).
      
    
    - `left_side_userlist` (optional)
      Type: boolean
      
      Whether the users list on left sidebar in narrow windows.
      
      This feature is not heavily used and is likely to be reworked.
      
    
    - `emojiset` (optional)
      Type: string
      
      The user's configured [emoji set](/help/emoji-and-emoticons#use-emoticons),
      used to display emoji to the user everywhere they appear in the UI.
      
      - "google" - Google modern
      - "twitter" - Twitter
      - "text" - Plain text
      
    
    - `demote_inactive_streams` (optional)
      Type: integer
      
      Whether to [hide inactive channels](/help/manage-inactive-channels) in the left sidebar.
      
      - 1 - Automatic
      - 2 - Always
      - 3 - Never
      
    
    - `user_list_style` (optional)
      Type: integer
      
      The style selected by the user for the right sidebar user list.
      
      - 1 - Compact
      - 2 - With status
      - 3 - With avatar and status
      
      **Changes**: New in Zulip 6.0 (feature level 141).
      
    
    - `web_animate_image_previews` (optional)
      Type: string
      
      Controls how animated images should be played in the message feed in the web/desktop application.
      
      - "always" - Always play the animated images in the message feed.
      - "on_hover" - Play the animated images on hover over them in the message feed.
      - "never" - Never play animated images in the message feed.
      
      **Changes**: New in Zulip 9.0 (feature level 275).
      
    
    - `web_stream_unreads_count_display_policy` (optional)
      Type: integer
      
      Configuration for which channels should be displayed with a numeric unread count in the left sidebar.
      Channels that do not have an unread count will have a simple dot indicator for whether there are any
      unread messages.
      
      - 1 - All channels
      - 2 - Unmuted channels and topics
      - 3 - No channels
      
      **Changes**: New in Zulip 8.0 (feature level 210).
      
    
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
      
    
    - `web_left_sidebar_topics_order` (optional)
      Type: integer
      
      Whether the web/desktop application's left sidebar lists a
      channel's resolved topics after its unresolved ones.
      Subscriptions can override this per channel with the
      subscription property of the same name.
      
      - 1 - All topics in order of recent activity
      - 2 - Resolved topics after unresolved topics
      
      **Changes**: New in Zulip 14.0 (feature level 525).
      
    
    - `web_left_sidebar_show_channel_folders` (optional)
      Type: boolean
      
      Determines whether [channel folders](/help/channel-folders)
      are used to organize how channels are displayed in the
      web/desktop application's left sidebar.
      
      **Changes**: New in Zulip 11.0 (feature level 411).
      
    
    - `web_left_sidebar_unreads_count_summary` (optional)
      Type: boolean
      
      Determines whether the web/desktop application's left sidebar displays
      the unread message count summary.
      
      **Changes**: New in Zulip 11.0 (feature level 398).
      
    
    - `enable_stream_desktop_notifications` (optional)
      Type: boolean
      
      Enable visual desktop notifications for channel messages.
      
    
    - `enable_stream_email_notifications` (optional)
      Type: boolean
      
      Enable email notifications for channel messages.
      
    
    - `enable_stream_push_notifications` (optional)
      Type: boolean
      
      Enable mobile notifications for channel messages.
      
    
    - `enable_stream_audible_notifications` (optional)
      Type: boolean
      
      Enable audible desktop notifications for channel messages.
      
    
    - `notification_sound` (optional)
      Type: string
      
      Notification sound name.
      
    
    - `enable_desktop_notifications` (optional)
      Type: boolean
      
      Enable visual desktop notifications for direct messages and @-mentions.
      
    
    - `enable_sounds` (optional)
      Type: boolean
      
      Enable audible desktop notifications for direct messages and
      @-mentions.
      
    
    - `enable_offline_email_notifications` (optional)
      Type: boolean
      
      Enable email notifications for direct messages and @-mentions received
      when the user is offline.
      
    
    - `enable_offline_push_notifications` (optional)
      Type: boolean
      
      Enable mobile notification for direct messages and @-mentions received
      when the user is offline.
      
    
    - `enable_online_push_notifications` (optional)
      Type: boolean
      
      Enable mobile notification for direct messages and @-mentions received
      when the user is online.
      
    
    - `enable_followed_topic_desktop_notifications` (optional)
      Type: boolean
      
      Enable visual desktop notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `enable_followed_topic_email_notifications` (optional)
      Type: boolean
      
      Enable email notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `enable_followed_topic_push_notifications` (optional)
      Type: boolean
      
      Enable push notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `enable_followed_topic_audible_notifications` (optional)
      Type: boolean
      
      Enable audible desktop notifications for messages sent to followed topics.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `enable_digest_emails` (optional)
      Type: boolean
      
      Enable digest emails when the user is away.
      
    
    - `enable_marketing_emails` (optional)
      Type: boolean
      
      Enable marketing emails. Has no function outside Zulip Cloud.
      
    
    - `enable_login_emails` (optional)
      Type: boolean
      
      Enable email notifications for new logins to account.
      
    
    - `message_content_in_email_notifications` (optional)
      Type: boolean
      
      Include the message's content in email notifications for new messages.
      
    
    - `pm_content_in_desktop_notifications` (optional)
      Type: boolean
      
      Include content of direct messages in desktop notifications.
      
    
    - `wildcard_mentions_notify` (optional)
      Type: boolean
      
      Whether wildcard mentions (E.g. @**all**) should send notifications
      like a personal mention.
      
    
    - `enable_followed_topic_wildcard_mentions_notify` (optional)
      Type: boolean
      
      Whether wildcard mentions (e.g., @**all**) in messages sent to followed topics
      should send notifications like a personal mention.
      
      **Changes**: New in Zulip 8.0 (feature level 189).
      
    
    - `desktop_icon_count_display` (optional)
      Type: integer
      
      Unread count badge (appears in desktop sidebar and browser tab)
      
      - 1 - All unread messages
      - 2 - DMs, mentions, and followed topics
      - 3 - DMs and mentions
      - 4 - None
      
      **Changes**: In Zulip 8.0 (feature level 227), added `DMs, mentions,
      and followed topics` option, renumbering the options to insert it in
      order.
      
    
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
      
    
    - `automatically_follow_topics_policy` (optional)
      Type: integer
      
      Which [topics to follow automatically](/help/mute-a-topic).
      
      - 1 - Topics the user participates in
      - 2 - Topics the user sends a message to
      - 3 - Topics the user starts
      - 4 - Never
      
      **Changes**: New in Zulip 8.0 (feature level 214).
      
    
    - `automatically_unmute_topics_in_muted_streams_policy` (optional)
      Type: integer
      
      Which [topics to unmute automatically in muted channels](/help/mute-a-topic).
      
      - 1 - Topics the user participates in
      - 2 - Topics the user sends a message to
      - 3 - Topics the user starts
      - 4 - Never
      
      **Changes**: New in Zulip 8.0 (feature level 214).
      
    
    - `automatically_follow_topics_where_mentioned` (optional)
      Type: boolean
      
      Whether the server will automatically mark the user as following
      topics where the user is mentioned.
      
      **Changes**: New in Zulip 8.0 (feature level 235).
      
    
    - `resolved_topic_notice_auto_read_policy` (optional)
      Type: string
      
      Controls whether the resolved-topic notices are marked as read.
      
      - "always" - Always mark resolved-topic notices as read.
      - "except_followed" - Mark resolved-topic notices as read in topics not followed by the user.
      - "never" - Never mark resolved-topic notices as read.
      
      **Changes**: New in Zulip 11.0 (feature level 385).
      
    
    - `presence_enabled` (optional)
      Type: boolean
      
      Display the presence status to other users when online.
      
    
    - `enter_sends` (optional)
      Type: boolean
      
      Whether the user setting for [sending on pressing Enter](/help/configure-send-message-keys)
      in the compose box is enabled.
      
    
    - `enable_drafts_synchronization` (optional)
      Type: boolean
      
      A boolean parameter to control whether synchronizing drafts is enabled for
      the user. When synchronization is disabled, all drafts stored in the server
      will be automatically deleted from the server.
      
      This does not do anything (like sending events) to delete local copies of
      drafts stored in clients.
      
    
    - `email_notifications_batching_period_seconds` (optional)
      Type: integer
      
      The duration (in seconds) for which the server should wait to batch
      email notifications before sending them.
      
    
    - `available_notification_sounds` (optional)
      Type: Array<string>
      
      Array containing the names of the notification sound options
      supported by this Zulip server. Only relevant to support UI
      for configuring notification sounds.
      
      
      Items:
        Type: string
    
    - `emojiset_choices` (optional)
      Type: Array<object>
      
      Array of dictionaries where each dictionary describes an emoji set
      supported by this version of the Zulip server.
      
      Only relevant to clients with configuration UI for choosing an emoji set;
      the currently selected emoji set is available in the `emojiset` key.
      
      See [PATCH /settings](/api/update-settings) for details on
      the meaning of this setting.
      
      
      Items:
        Type: object
        
        Object describing a emoji set.
        
        
        - `key` (optional)
          Type: string
          
          The key or the name of the emoji set which will be the value
          of `emojiset` if this emoji set is chosen.
          
        
        - `text` (optional)
          Type: string
          
          The text describing the emoji set.
          
        
        Additional properties: false
    
    - `send_private_typing_notifications` (optional)
      Type: boolean
      
      Whether [typing notifications](/help/typing-notifications) be sent when composing
      direct messages.
      
      **Changes**: New in Zulip 5.0 (feature level 105).
      
    
    - `send_stream_typing_notifications` (optional)
      Type: boolean
      
      Whether [typing notifications](/help/typing-notifications) be sent when composing
      channel messages.
      
      **Changes**: New in Zulip 5.0 (feature level 105).
      
    
    - `send_read_receipts` (optional)
      Type: boolean
      
      Whether other users are allowed to see whether you've
      read messages.
      
      **Changes**: New in Zulip 5.0 (feature level 105).
      
    
    - `allow_private_data_export` (optional)
      Type: boolean
      
      Whether organization administrators are allowed to
      export your private data.
      
      **Changes**: New in Zulip 10.0 (feature level 293).
      
    
    - `email_address_visibility` (optional)
      Reference: [EmailAddressVisibility](/api/models/emailaddressvisibility.md); Type: EmailAddressVisibility
      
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
      
    
    - `web_navigate_to_sent_message` (optional)
      Type: boolean
      
      Web/desktop app setting for whether the user's view should
      automatically go to the conversation where they sent a message.
      
      **Changes**: New in Zulip 9.0 (feature level 268). Previously,
      this behavior was not configurable.
      
    
    - `web_right_click_opens_message_actions_menu` (optional)
      Type: boolean
      
      Web/desktop app setting for whether right-clicking on a message
      opens the message actions menu instead of the browser's context menu.
      
      **Changes**: New in Zulip 14.0 (feature level 526).
      
    
    Additional properties: false
  
  - `realm_users` (optional)
    Type: Array<User>
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    A array of dictionaries where each entry describes a user
    whose account has not been deactivated. Note that unlike
    the usual User dictionary, this does not contain the `is_active`
    key, as all the users present in this array have active accounts.
    
    If the current user is a guest whose access to users is limited by a
    `can_access_all_users_group` policy, and the event queue was registered
    with the `user_list_incomplete` client capability, then users that the
    current user cannot access will not be included in this array. If the
    current user's access to a user is restricted but the client lacks this
    capability, then that inaccessible user will appear in the users array as
    an "Unknown user" object with the usual format but placeholder data whose
    only variable content is the user ID.
    
    See also `cross_realm_bots` and `realm_non_active_users`.
    
    **Changes**: Before Zulip 8.0 (feature level 232), the
    `user_list_incomplete` client capability did not exist, and so all
    clients whose access to a new user was prevented by
    `can_access_all_users_group` policy would receive a fake "Unknown
    user" event for such users.
    
    
    Items:
      Reference: [User](/api/models/user.md); Type: UserBase & any
  
  - `realm_non_active_users` (optional)
    Type: Array<User>
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    A array of dictionaries where each entry describes a user
    whose account has been deactivated. Note that unlike
    the usual User dictionary this does not contain the `is_active`
    key as all the users present in this array have deactivated
    accounts.
    
    
    Items:
      Reference: [User](/api/models/user.md); Type: UserBase & any
  
  - `avatar_source` (optional)
    Type: string
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    The avatar data source type for the current user. Valid values are:
    
    - "G" = Hosted by Gravatar
    - "J" = Generated using Jdenticon
    - "U" = Uploaded by user
    
    **Changes**: The "J" value is new in Zulip 12.0 (feature level 466).
    The avatar data source type for the current user.
    
  
  - `avatar_url_medium` (optional)
    Type: string
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    The avatar URL for the current user at 500x500 resolution, appropriate
    for use in settings UI showing the user's avatar.
    
  
  - `avatar_url` (optional)
    Type: string
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    The URL of the avatar for the current user at 100x100
    resolution. See also `avatar_url_medium`.
    
  
  - `can_create_streams` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is allowed to create at least one type
    of channel with the organization's [channel creation
    policy](/help/configure-who-can-create-channels). Its value will
    always equal `can_create_public_streams || can_create_private_streams`.
    
    **Changes**: Deprecated in Zulip 5.0 (feature level 102), when
    the new `create_private_stream_policy` and
    `create_public_stream_policy` properties introduced the
    possibility that a user could only create one type of channel.
    
    This field will be removed in a future release.
    
    
    deprecated: true
  
  - `can_create_public_streams` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is allowed to create public channels with
    the organization's [channel creation policy](/help/configure-who-can-create-channels).
    
    **Changes**: New in Zulip 5.0 (feature level 102). In older
    versions, the deprecated `can_create_streams` property should be
    used to determine whether the user can create public channels.
    
  
  - `can_create_private_streams` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is allowed to create private channels with
    the organization's [channel creation policy](/help/configure-who-can-create-channels).
    
    **Changes**: New in Zulip 5.0 (feature level 102). In older
    versions, the deprecated `can_create_streams` property should be
    used to determine whether the user can create private channels.
    
  
  - `can_create_web_public_streams` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is allowed to create public channels with
    the organization's [channel creation policy](/help/configure-who-can-create-channels).
    
    Note that this will be false if the Zulip server does not have the
    `WEB_PUBLIC_STREAMS_ENABLED` setting enabled or if the organization has
    not enabled the `enable_spectator_access` realm setting.
    
    **Changes**: New in Zulip 5.0 (feature level 103).
    
  
  - `can_subscribe_other_users` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is allowed to subscribe other users to channels with
    the organization's [channels policy](/help/configure-who-can-invite-to-channels).
    
  
  - `can_invite_others_to_realm` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user [is allowed to invite others][who-can-send-invitations]
    to the organization.
    
    **Changes**: New in Zulip 4.0 (feature level 51).
    
    [who-can-send-invitations]: /help/restrict-account-creation#change-who-can-send-invitations
    
  
  - `is_admin` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is at least an [organization administrator](/api/roles-and-permissions).
    
  
  - `is_owner` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is an [organization owner](/api/roles-and-permissions).
    
    **Changes**: New in Zulip 3.0 (feature level 11).
    
  
  - `is_moderator` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is at least an [organization moderator](/api/roles-and-permissions).
    
    **Changes**: Prior to Zulip 11.0 (feature level 380), this was only true
    for users whose role was exactly the moderator role.
    
    New in Zulip 4.0 (feature level 60).
    
  
  - `is_guest` (optional)
    Type: boolean
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Whether the current user is a [guest user](/api/roles-and-permissions).
    
  
  - `user_id` (optional)
    Type: integer
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    The unique ID for the current user.
    
  
  - `email` (optional)
    Type: string
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    The Zulip API email address for the current user. See also
    `delivery_email`; these may be the same or different depending
    on the user's `email_address_visibility` policy.
    
  
  - `delivery_email` (optional)
    Type: string
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    The user's email address, appropriate for UI for changing
    the user's email address. See also `email`.
    
  
  - `full_name` (optional)
    Type: string
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    The full name of the current user.
    
  
  - `cross_realm_bots` (optional)
    Type: Array<UserBase & any>
    
    Present if `realm_user` is present in `fetch_event_types`.
    
    Array of dictionaries where each dictionary contains details of
    a single cross realm bot. Cross-realm bots are special system bot accounts
    like Notification Bot.
    
    Most clients will want to combine this with `realm_users` in many
    contexts.
    
    
    Items:
      Type: UserBase & any
      
      allOf:
        Reference: [UserBase](/api/models/userbase.md); Type: UserBase
        
        A dictionary containing basic data on a given Zulip user.
        
        **Changes**: Removed `is_billing_admin` field in Zulip 10.0 (feature level 363), as it was
        replaced by the `can_manage_billing_group` realm setting.
        
      
        Type: any
        
        - `user_id` (optional)
          Type: any
        
        - `delivery_email` (optional)
          Type: any
        
        - `email` (optional)
          Type: any
        
        - `full_name` (optional)
          Type: any
        
        - `date_joined` (optional)
          Type: any
        
        - `is_active` (optional)
          Type: any
        
        - `is_owner` (optional)
          Type: any
        
        - `is_admin` (optional)
          Type: any
        
        - `is_guest` (optional)
          Type: any
        
        - `is_bot` (optional)
          Type: any
        
        - `is_system_bot` (optional)
          Type: boolean
          
          Whether the user is a system bot. System bots are special
          bot user accounts that are managed by the system, rather than
          the organization's administrators.
          
          **Changes**: This field was called `is_cross_realm_bot`
          before Zulip 5.0 (feature level 83).
          
        
        - `bot_type` (optional)
          Type: any; nullable
        
        - `bot_owner_id` (optional)
          Type: any; nullable
        
        - `role` (optional)
          Type: any
        
        - `timezone` (optional)
          Type: any
        
        - `avatar_url` (optional)
          Type: any; nullable
        
        - `avatar_version` (optional)
          Type: any
        
        - `is_imported_stub` (optional)
          Type: any
        
        Additional properties: false
  
  - `server_report_message_types` (optional)
    Type: Array<object>
    
    Present if `realm` is present in `fetch_event_types`.
    
    A list of objects where each object describes a supported
    report type for the [message report](/help/report-a-message)
    feature.
    
    **Changes**: New in Zulip 12.0 (feature level 435).
    
    
    Items:
      Type: object
      
      - `key` (optional)
        Type: string
        
        The unique ID for the report message type.
        
      
      - `name` (optional)
        Type: string
        
        The user-facing string for the report message type, to be
        displayed in the report message UI, in the user's language.
        Note that the actual report will use the name for this type
        in the organization's default language.
        
      
      Additional properties: false
  
  - `server_supported_permission_settings` (optional)
    Type: object
    
    Present if `realm` is present in `fetch_event_types`.
    
    Metadata detailing the valid values for permission settings that
    use [group-setting values](/api/group-setting-values). Clients
    should use these data as explained in the
    [main documentation](/api/group-setting-values#permitted-values)
    to determine what values to present as possible values for these
    settings in UI components.
    
    **Changes**: Before Zulip 10.0 (feature level 326), this part of
    the response had a documented-as-unstable format not suitable
    for general client use, and should be ignored.
    
    New in Zulip 8.0 (feature level 221).
    
    
    - `realm` (optional)
      Type: object
      
      Configuration for realm level group permission settings.
      
      
      Additional properties: 
        Reference: [GroupPermissionSetting](/api/models/grouppermissionsetting.md); Type: GroupPermissionSetting
        
        Configuration for a group permission setting specifying the groups
        to which the setting can be set to and the default values for the
        setting.
        
        **Changes**: Removed `allow_owners_group` field in Zulip 10.0 (feature level 326), as we now
        support anonymous user groups. Previously, the `role:owners` system group was
        not offered when `allow_owners_group` was false.
        
        Removed unnecessary `id_field_name` field in Zulip 10.0 (feature level 326). Previously,
        this always had the value of `"{setting_name}_id"`; it was an internal implementation
        detail of the server not intended to be included in the API.
        
    
    - `stream` (optional)
      Type: object
      
      Configuration for channel level group permission settings.
      
      
      Additional properties: 
        Reference: [GroupPermissionSetting](/api/models/grouppermissionsetting.md); Type: GroupPermissionSetting
        
        Configuration for a group permission setting specifying the groups
        to which the setting can be set to and the default values for the
        setting.
        
        **Changes**: Removed `allow_owners_group` field in Zulip 10.0 (feature level 326), as we now
        support anonymous user groups. Previously, the `role:owners` system group was
        not offered when `allow_owners_group` was false.
        
        Removed unnecessary `id_field_name` field in Zulip 10.0 (feature level 326). Previously,
        this always had the value of `"{setting_name}_id"`; it was an internal implementation
        detail of the server not intended to be included in the API.
        
    
    - `group` (optional)
      Type: object
      
      Configuration for group level group permission settings.
      
      
      Additional properties: 
        Reference: [GroupPermissionSetting](/api/models/grouppermissionsetting.md); Type: GroupPermissionSetting
        
        Configuration for a group permission setting specifying the groups
        to which the setting can be set to and the default values for the
        setting.
        
        **Changes**: Removed `allow_owners_group` field in Zulip 10.0 (feature level 326), as we now
        support anonymous user groups. Previously, the `role:owners` system group was
        not offered when `allow_owners_group` was false.
        
        Removed unnecessary `id_field_name` field in Zulip 10.0 (feature level 326). Previously,
        this always had the value of `"{setting_name}_id"`; it was an internal implementation
        detail of the server not intended to be included in the API.
        
    
    Additional properties: false
  
  - `max_bulk_subscription_messages` (optional)
    Type: number
    
    The maximum number of affected users for which the server will respect the
    [`send_new_subscription_messages` parameter][new-subs], when subscribing
    users to a channel, and the [`send_messages_to_removed_subscribers`
    parameter][removed-subs], when unsubscribing users from a channel.
    
    **Changes**: Prior to Zulip 13.0 (feature level 515), this field
    was named `max_bulk_new_subscription_messages` as it only applied when
    subscribing users to a channel.
    
    New in Zulip 11.0 (feature level 397).
    
    [new-subs]: /api/subscribe#parameter-send_new_subscription_messages
    [removed-subs]: /api/unsubscribe#parameter-send_messages_to_removed_subscribers
    
    
    Example:
    
    ```json
    100
    ```
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/register' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'apply_markdown=true&client_gravatar=false&include_subscribers=true&slim_presence=true&presence_history_limit_days=365&event_types=message&all_public_streams=true&notification_settings_null=true&fetch_event_types=message&narrow=channel%2CDenmark&idle_queue_timeout=3600'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'apply_markdown=true&client_gravatar=false&include_subscribers=true&slim_presence=true&presence_history_limit_days=365&event_types=message&all_public_streams=true&notification_settings_null=true&fetch_event_types=message&narrow=channel%2CDenmark&idle_queue_timeout=3600',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/register',
    data='apply_markdown=true&client_gravatar=false&include_subscribers=true&slim_presence=true&presence_history_limit_days=365&event_types=message&all_public_streams=true&notification_settings_null=true&fetch_event_types=message&narrow=channel%2CDenmark&idle_queue_timeout=3600'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
