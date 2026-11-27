# Send a message

`POST /messages`

Send a [channel message](/help/introduction-to-topics) or a
[direct message](/help/direct-messages).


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

- `type` (required)
  Type: string
  
  The type of message to be sent.
  
  `"direct"` for a direct message and `"stream"` or `"channel"` for a
  channel message.
  
  **Changes**: In Zulip 9.0 (feature level 248), `"channel"` was added as
  an additional value for this parameter to request a channel message.
  
  In Zulip 7.0 (feature level 174), `"direct"` was added as
  the preferred way to request a direct message, deprecating the original
  `"private"`. While `"private"` is still supported for requesting direct
  messages, clients are encouraged to use to the modern convention with
  servers that support it, because support for `"private"` will eventually
  be removed.
  
  
  enum: ["direct","channel","stream","private"]
  
  Example:
  
  ```json
  "direct"
  ```

- `to` (required)
  Type: string | integer | Array<string> | Array<integer>
  
  The channel or users receiving the message.
  
  For channel messages, this is either the name or integer ID of the
  channel.
  
  For direct messages, this is either a list containing integer user IDs or
  a list containing string Zulip API email addresses. The ID or email
  address of the user sending the message can be included in the list, but
  will be ignored by the server, unless the user sending the message is the
  only recipient of the message.
  
  **Changes**: In Zulip 2.0.0, support for using user/channel IDs was added.
  
  
  Example:
  
  ```json
  [
    9,
    10
  ]
  ```
  
  oneOf:
    Type: string
  
    Type: integer
  
    Type: Array<string>
    
    Items:
      Type: string
  
    Type: Array<integer>
    
    minLength: 1
    
    Items:
      Type: integer

- `content` (required)
  Reference: [RequiredContent](/api/models/requiredcontent.md); Type: RequiredContent
  
  The content of the message.
  
  Clients should use the `max_message_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum message size.
  
  
  Example:
  
  ```json
  "Hello"
  ```

- `topic` (optional)
  Type: string
  
  The topic of the message. Only required for channel messages
  (`"type": "stream"` or `"type": "channel"`), ignored otherwise.
  
  Clients should use the `max_topic_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum topic length.
  
  Note: When `"(no topic)"` or the value of `realm_empty_topic_display_name`
  found in the [POST /register](/api/register-queue) response is used for this
  parameter, it is interpreted as an empty string.
  
  When [topics are required](/help/require-topics), this parameter can't
  be `"(no topic)"`, an empty string, or the value of `realm_empty_topic_display_name`.
  
  **Changes**: Before Zulip 10.0 (feature level 370), `"(no topic)"`
  was not interpreted as an empty string.
  
  Before Zulip 10.0 (feature level 334), empty string
  was not a valid topic name for channel messages.
  
  New in Zulip 2.0.0. Previous Zulip releases encoded
  this as `subject`, which is currently a deprecated alias.
  
  
  Example:
  
  ```json
  "Castle"
  ```

- `queue_id` (optional)
  Type: string
  
  For clients supporting
  [local echo](https://zulip.readthedocs.io/en/latest/subsystems/sending-messages.html#local-echo),
  the [event queue](/api/register-queue) ID for the client.
  
  If passed, `local_id` is required.
  
  If the message is successfully sent, the server will include
  `local_message_id` in the [`message` event](/api/get-events#message) that
  the client with this `queue_id` will receive.
  
  
  Example:
  
  ```json
  "fb67bf8a-c031-47cc-84cf-ed80accacda8"
  ```

- `local_id` (optional)
  Type: string
  
  For clients supporting
  [local echo](https://zulip.readthedocs.io/en/latest/subsystems/sending-messages.html#local-echo),
  a unique string-format identifier chosen freely by the client.
  
  If passed, `queue_id` is required.
  
  If the message is successfully sent, the server will pass it back to
  the client without inspecting it as `local_message_id` in the
  [`message` event](/api/get-events#message) that the client with the
  above `queue_id` will receive.
  
  
  Example:
  
  ```json
  "100.01"
  ```

- `read_by_sender` (optional)
  Type: boolean
  
  Whether the message should be initially marked read by its
  sender. If unspecified, the server uses a heuristic based
  on the client name.
  
  **Changes**: New in Zulip 8.0 (feature level 236).
  
  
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
    "msg": "",
    "id": 42,
    "message_url": "https://example.zulipchat.com/#narrow/channel/7-test-here/topic/test/near/42",
    "message_link": "[#test here > test @ 💬](https://example.zulipchat.com/#narrow/channel/7-test-here/topic/test/near/42)",
    "automatic_new_visibility_policy": 2,
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `id` (required)
    Type: integer
    
    The unique ID assigned to the sent message.
    
  
  - `message_url` (required)
    Type: string
    
    A URL that [links directly to the sent
    message](/help/link-to-a-message-or-conversation#get-a-link-to-a-specific-message)
    within its conversation.
    
    For channel messages, [the channel's name is included in the
    URL](/api/zulip-urls#encoding-channels) only when the sender has access to
    the channel's metadata. Otherwise, a URL referencing the channel by ID alone
    is returned, so that the channel's name is not revealed to a sender who
    cannot otherwise access it (such as a bot with permission to post to the
    channel but not to read it).
    
    **Changes**: New in Zulip 13.0 (feature level 508).
    
  
  - `message_link` (required)
    Type: string
    
    A [Markdown link](/help/format-your-message-using-markdown#links) to the
    sent message within its conversation, matching the link produced by the
    ["Copy link to
    message"](/help/link-to-a-message-or-conversation#get-a-link-to-a-specific-message)
    feature in the Zulip web app; for example,
    `[#channel name > topic name @ 💬](message_url)`.
    
    For direct messages, and for channel messages where the channel name is
    omitted from `message_url` as described above, this is the same plain URL as
    `message_url` since there is no suitable text label for the Markdown link
    formatting.
    
    **Changes**: New in Zulip 13.0 (feature level 508).
    
  
  - `automatic_new_visibility_policy` (optional)
    Type: integer
    
    If the message's sender had configured their [visibility policy settings](/help/mute-a-topic)
    to potentially automatically follow or unmute topics when sending messages,
    and one of these policies did in fact change the user's visibility policy
    for the topic where this message was sent, the new value for that user's
    visibility policy for the recipient topic.
    
    Only present if the sender's visibility was in fact changed.
    
    The value can be either [unmuted or followed](/api/update-user-topic#parameter-visibility_policy).
    
    Clients will also be notified about the change in policy via a
    `user_topic` event as usual. This field is intended to be used by clients
    to explicitly inform the user when a topic's visibility policy was changed
    automatically due to sending a message.
    
    For example, the Zulip web application uses this field to decide whether
    to display a warning or notice suggesting to unmute the topic after
    sending a message to a muted channel. Such a notice would be confusing in
    the event that the act of sending the message had already resulted in the
    user automatically unmuting or following the topic in question.
    
    **Changes**: New in Zulip 8.0 (feature level 218).
    
    
    enum: [2,3]
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [NonExistingChannelNameError](/api/models/nonexistingchannelnameerror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when a channel message is sent to a channel
    that does not exist:
    

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when a direct message is sent to a user
    that does not exist:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Invalid email 'eeshan@zulip.com'",
      "result": "error"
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
curl -X POST 'https://example.zulipchat.com/api/v1/messages' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'type=direct&to=9&to=10&content=Hello&topic=Castle&queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8&local_id=100.01&read_by_sender=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'type=direct&to=9&to=10&content=Hello&topic=Castle&queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8&local_id=100.01&read_by_sender=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/messages',
    data='type=direct&to=9&to=10&content=Hello&topic=Castle&queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8&local_id=100.01&read_by_sender=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
