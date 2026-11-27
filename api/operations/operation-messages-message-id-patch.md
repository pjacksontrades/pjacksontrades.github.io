# Edit a message

`PATCH /messages/{message_id}`

Update the content, topic, or channel of the message with the specified
ID.

You can [resolve topics](/help/resolve-a-topic) by editing the topic to
`✔ {original_topic}` with the `propagate_mode` parameter set to
`"change_all"`.

See [configuring message editing][config-message-editing] for detailed
documentation on when users are allowed to edit message content, and
[restricting moving messages][restrict-move-messages] for detailed
documentation on when users are allowed to change a message's topic
and/or channel.

The relevant realm settings in the API that are related to the above
linked documentation on when users are allowed to update messages are:

- `allow_message_editing`
- `can_resolve_topics_group`
- `can_move_messages_between_channels_group`
- `can_move_messages_between_topics_group`
- `message_content_edit_limit_seconds`
- `move_messages_within_stream_limit_seconds`
- `move_messages_between_streams_limit_seconds`

More details about these realm settings can be found in the
[`POST /register`](/api/register-queue) response or in the documentation
of the [`realm op: update_dict`](/api/get-events#realm-update_dict)
event in [`GET /events`](/api/get-events).

**Changes**: Prior to Zulip 10.0 (feature level 367), the permission for
resolving a topic was managed by `can_move_messages_between_topics_group`.
As of this feature level, users belonging to the `can_resolve_topics_group`
will have the permission to [resolve topics](/help/resolve-a-topic) in the organization.

In Zulip 10.0 (feature level 316), `edit_topic_policy`
was removed and replaced by `can_move_messages_between_topics_group`
realm setting.

**Changes**: In Zulip 10.0 (feature level 310), `move_messages_between_streams_policy`
was removed and replaced by `can_move_messages_between_channels_group`
realm setting.

Prior to Zulip 7.0 (feature level 172), anyone could add a
topic to channel messages without a topic, regardless of the organization's
[topic editing permissions](/help/restrict-moving-messages). As of this
feature level, messages without topics have the same restrictions for
topic edits as messages with topics.

Before Zulip 7.0 (feature level 172), by using the `change_all` value for
the `propagate_mode` parameter, users could move messages after the
organization's configured time limits for changing a message's topic or
channel had passed. As of this feature level, the server will [return an
error](/api/update-message#response) with `"code":
"MOVE_MESSAGES_TIME_LIMIT_EXCEEDED"` if users, other than organization
administrators or moderators, try to move messages after these time
limits have passed.

Before Zulip 7.0 (feature level 162), users who were not administrators or
moderators could only edit topics if the target message was sent within the
last 3 days. As of this feature level, that time limit is now controlled by
the realm setting `move_messages_within_stream_limit_seconds`. Also at this
feature level, a similar time limit for moving messages between channels was
added, controlled by the realm setting
`move_messages_between_streams_limit_seconds`. Previously, all users who
had permission to move messages between channels did not have any time limit
restrictions when doing so.

Before Zulip 7.0 (feature level 159), editing channels and topics of messages
was forbidden if the realm setting for `allow_message_editing` was `false`,
regardless of an organization's configuration for the realm settings
`edit_topic_policy` or `move_messages_between_streams_policy`.

Before Zulip 7.0 (feature level 159), message senders were allowed to edit
the topic of their messages indefinitely.

In Zulip 5.0 (feature level 75), the `edit_topic_policy` realm setting
was added, replacing the `allow_community_topic_editing` boolean.

In Zulip 4.0 (feature level 56), the `move_messages_between_streams_policy`
realm setting was added.

[config-message-editing]: /help/restrict-message-editing-and-deletion
[restrict-move-messages]: /help/restrict-moving-messages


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

- `message_id` (path, integer, required) - The target message's ID.

  Type: integer

Request body: application/x-www-form-urlencoded

Type: object

- `topic` (optional)
  Type: string
  
  The topic to move the message(s) to, to request changing the topic.
  
  Clients should use the `max_topic_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum topic length
  
  Should only be sent when changing the topic, and will throw an error
  if the target message is not a channel message.
  
  Note: When the value of `realm_empty_topic_display_name` found in
  the [POST /register](/api/register-queue) response is used for this
  parameter, it is interpreted as an empty string.
  
  When [topics are required](/help/require-topics), this parameter can't
  be `"(no topic)"`, an empty string, or the value of `realm_empty_topic_display_name`.
  
  You can [resolve topics](/help/resolve-a-topic) by editing the topic to
  `✔ {original_topic}` with the `propagate_mode` parameter set to
  `"change_all"`. The empty string topic cannot be marked as resolved.
  
  **Changes**: Before Zulip 10.0 (feature level 334), empty string
  was not a valid topic name for channel messages.
  
  New in Zulip 2.0.0. Previous Zulip releases encoded this as `subject`,
  which is currently a deprecated alias.
  
  
  Example:
  
  ```json
  "Castle"
  ```

- `propagate_mode` (optional)
  Type: string
  
  Which message(s) should be edited:
  
  - `"change_later"`: The target message and all following messages.
  - `"change_one"`: Only the target message.
  - `"change_all"`: All messages in this topic.
  
  Only the default value of `"change_one"` is valid when editing
  only the content of a message.
  
  This parameter determines both which messages get moved and also whether
  clients that are currently narrowed to the topic containing the message
  should navigate or adjust their compose box recipient to point to the
  post-edit channel/topic.
  
  
  default: "change_one"
  
  enum: ["change_one","change_later","change_all"]
  
  Example:
  
  ```json
  "change_all"
  ```

- `send_notification_to_old_thread` (optional)
  Type: boolean
  
  Whether to send an automated message to the old topic to
  notify users where the messages were moved to.
  
  **Changes**: Before Zulip 6.0 (feature level 152), this parameter
  had a default of `true` and was ignored unless the channel was changed.
  
  New in Zulip 3.0 (feature level 9).
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

- `send_notification_to_new_thread` (optional)
  Type: boolean
  
  Whether to send an automated message to the new topic to
  notify users where the messages came from.
  
  If the move is just [resolving/unresolving a topic](/help/resolve-a-topic),
  this parameter will not trigger an additional notification.
  
  **Changes**: Before Zulip 6.0 (feature level 152), this parameter
  was ignored unless the channel was changed.
  
  New in Zulip 3.0 (feature level 9).
  
  
  default: true
  
  Example:
  
  ```json
  true
  ```

- `content` (optional)
  Reference: [OptionalContent](/api/models/optionalcontent.md); Type: OptionalContent
  
  The updated content of the target message.
  
  Clients should use the `max_message_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum message size.
  
  Note that a message's content and channel cannot be changed at the
  same time, so sending both `content` and `stream_id` parameters will
  throw an error.
  
  
  Example:
  
  ```json
  "Hello"
  ```

- `prev_content_sha256` (optional)
  Type: string
  
  An optional SHA-256 hash of the previous raw content of the message
  that the client has at the time of the request.
  
  If provided, the server will return an error if it does not match the
  SHA-256 hash of the message's content stored in the database.
  
  Clients can use this feature to prevent races where multiple clients
  save conflicting edits to a message.
  
  **Changes**: New in Zulip 11.0 (feature level 379).
  
  
  Example:
  
  ```json
  "6ae8a75555209fd6c44157c0aed8016e763ff435a19cf186f76863140143ff72"
  ```

- `stream_id` (optional)
  Type: integer
  
  The channel ID to move the message(s) to, to request moving
  messages to another channel.
  
  Should only be sent when changing the channel. Will throw an error
  if the target message is not a channel message.
  
  Note that a message's content and channel cannot be changed at the
  same time, so sending both `content` and `stream_id` parameters will
  throw an error.
  
  **Changes**: Prior to Zulip 13.0 (feature level 509), passing the channel
  ID that the target message is currently in was processed as a successful
  channel move, even if the target message was not moved (i.e., neither its
  channel nor topic were changed).
  
  New in Zulip 3.0 (feature level 1).
  
  
  Example:
  
  ```json
  43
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
    "result": "success",
    "msg": "",
    "detached_uploads": [
      {
        "id": 3,
        "name": "1253601-1.jpg",
        "path_id": "2/5d/BD5NRptFxPDKY3RUKwhhup8r/1253601-1.jpg",
        "size": 1339060,
        "create_time": 1687984706,
        "message_ids": []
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
  
  - `detached_uploads` (optional)
    Type: Array<Attachment>
    
    Details on all files uploaded by the acting user whose only references
    were removed when editing this message. Clients should ask the acting user
    if they wish to delete the uploaded files returned in this response,
    which might otherwise remain visible only in message edit history.
    
    Note that [access to message edit history][edit-history-access]
    is configurable; this detail may be important in presenting the
    question clearly to users.
    
    New in Zulip 10.0 (feature level 285).
    
    [edit-history-access]: /help/restrict-message-edit-history-access
    
    
    Items:
      Reference: [Attachment](/api/models/attachment.md); Type: Attachment
      
      Dictionary containing details of a file uploaded by a user.
      
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical JSON response for when one doesn't have the permission to
    edit a particular message:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "You don't have permission to edit this message",
      "result": "error"
    }
    ```
    
    - `msg` (optional)
      Type: any
      
      enum: ["Your organization has turned off message editing","You don't have permission to edit this message","The time limit for editing this message has past","Nothing to change","Topic can't be empty"]

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A special failed JSON response (`"code": "MOVE_MESSAGES_TIME_LIMIT_EXCEEDED"`)
    for when the user asked to move all messages in a topic
    (`"propagate_mode": "change_all"`) and the user can move at least one message
    but does not have permission to move the entire topic.
    
    This happens when the topic contains some messages that are older than an
    applicable time limit for the requested topic move (see
    `move_messages_within_stream_limit_seconds` and/or
    `move_messages_between_streams_limit_seconds` in the
    [`POST /register`](/api/register-queue) response).
    
    The error response contains data on which portion of this topic the user has
    permission to move. `first_message_id_allowed_to_move` is the oldest message
    ID in this topic that the user has permission to move.
    There are `total_messages_in_topic` in the topic, but the user only has
    permission to move the (most recent) `total_messages_allowed_to_move`
    messages.
    
    Clients should support this error code with
    `"first_message_id_allowed_to_move": null` for forward compatibility
    with future server versions that may use this error code with other
    propagation modes where the user does not have permission to move any
    messages, or where the server did not calculate the total message counts
    noted above.
    
    Clients can either only present the error to the user or, if
    `first_message_id_allowed_to_move` is not `null`, prompt the user to adjust
    their query with the above information.
    
    If clients choose to present a prompt for this error code, they should
    recommend the option of cancelling and (manually) asking a moderator to
    move the entire topic, since that's often a better experience than
    partially moving a topic. This API supports a client that wishes to allow
    the user to repeat the request with a `change_later` propagation mode and
    a target message ID of `first_message_id_allowed_to_move`, if the user
    desires to move only the portion of the topic that they can.
    
    Note that in a [private channel with protected history][private-channels],
    the Zulip security model requires that the above calculations only include
    messages the acting user has access to. So in the rare case of a user
    attempting to move a topic that started before the user joined a private
    channel with protected history, this API endpoint might move only the portion
    of a topic that they have access to, without this error or any confirmation
    dialog.
    
    **Changes**: Before Zulip 13.0 (feature level 505), this error
    response was only returned when the request's target message was
    itself within the time limit. As of this feature level, it is also
    returned when the target message is past the limit but at least one
    message in the topic is within it.
    
    New in Zulip 7.0 (feature level 172).
    
    [private-channels]: /help/channel-permissions#private-channels
    
    
    Example:
    
    ```json
    {
      "code": "MOVE_MESSAGES_TIME_LIMIT_EXCEEDED",
      "first_message_id_allowed_to_move": 123,
      "msg": "You only have permission to move the 2/5 most recent messages in this topic.",
      "result": "error",
      "total_messages_allowed_to_move": 2,
      "total_messages_in_topic": 5
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response for when the message was rejected because
    the message contains a stream wildcard mention, but the user doesn't have
    permission to use such a mention in this channel as the user is not present
    in `can_mention_many_users_group` and the channel contains a large number
    of subscribers.
    
    **Changes**: New in Zulip 8.0 (feature level 229). Previously, this
    error returned the `"BAD_REQUEST"` code.
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "You do not have permission to use channel wildcard mentions in this channel.",
      "code": "STREAM_WILDCARD_MENTION_NOT_ALLOWED"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response for when the message was rejected because
    the message contains a topic wildcard mention, but the user doesn't have
    permission to use such a mention in this topic as the user is not present
    in `can_mention_many_users_group` and the topic contains a large number
    of participants.
    
    **Changes**: New in Zulip 8.0 (feature level 229). Previously,
    `wildcard_mention_policy` was not enforced for topic mentions.
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "You do not have permission to use topic wildcard mentions in this topic.",
      "code": "TOPIC_WILDCARD_MENTION_NOT_ALLOWED"
    }
    ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/messages/43' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'topic=Castle&propagate_mode=change_all&send_notification_to_old_thread=true&send_notification_to_new_thread=true&content=Hello&prev_content_sha256=6ae8a75555209fd6c44157c0aed8016e763ff435a19cf186f76863140143ff72&stream_id=43'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/43', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'topic=Castle&propagate_mode=change_all&send_notification_to_old_thread=true&send_notification_to_new_thread=true&content=Hello&prev_content_sha256=6ae8a75555209fd6c44157c0aed8016e763ff435a19cf186f76863140143ff72&stream_id=43',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/messages/43',
    data='topic=Castle&propagate_mode=change_all&send_notification_to_old_thread=true&send_notification_to_new_thread=true&content=Hello&prev_content_sha256=6ae8a75555209fd6c44157c0aed8016e763ff435a19cf186f76863140143ff72&stream_id=43'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
