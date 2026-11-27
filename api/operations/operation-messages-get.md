# Get messages

`GET /messages`

This endpoint is the primary way to fetch messages. It is used by all official
Zulip clients (e.g. the web, desktop, mobile, and terminal clients) as well as
many bots, API clients, backup scripts, etc.

Most queries will specify a [narrow filter](/api/get-messages#parameter-narrow),
to fetch the messages matching any supported [search
query](/help/search-for-messages). If not specified, it will return messages
corresponding to the user's [combined feed](/help/combined-feed). There are two
ways to specify which messages matching the narrow filter to fetch:

- A range of messages, described by an `anchor` message ID (or a string-format
  specification of how the server should computer an anchor to use) and a maximum
  number of messages in each direction from that anchor.

- A rarely used variant (`message_ids`) where the client specifies the message IDs
  to fetch.

The server returns the matching messages, sorted by message ID, as well as some
metadata that makes it easy for a client to determine whether there are more
messages matching the query that were not returned due to the `num_before` and
`num_after` limits.

Note that a user's message history does not contain messages sent to
channels before they [subscribe](/api/subscribe), and newly created
bot users are not usually subscribed to any channels.

We recommend requesting at most 1000 messages in a batch, to avoid generating very
large HTTP responses. A maximum of 5000 messages can be obtained per request;
attempting to exceed this will result in an error.

**Changes**: The `message_ids` option is new in Zulip 10.0 (feature level 300).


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

- `anchor` (query, Anchor, optional) - Integer message ID to anchor fetching of new messages. Supports special
string values for when the client wants the server to compute the anchor
to use:

- `newest`: The most recent message.
- `oldest`: The oldest message.
- `first_unread`: The oldest unread message matching the
  query, if any; otherwise, the most recent message.
- `date`: The first message on or after the datetime indicated by the
  [`anchor_date`](#parameter-anchor_date), if any; otherwise, the most
  recent message.

**Changes**: The `date` value is new in Zulip 12.0 (feature level 445).

String values are new in Zulip 3.0 (feature level 1). The
`first_unread` functionality was supported in Zulip 2.1.x
and older by not sending `anchor` and using `use_first_unread_anchor`.

In Zulip 2.1.x and older, `oldest` can be emulated with
`"anchor": 0`, and `newest` with `"anchor": 10000000000000000`
(that specific large value works around a bug in Zulip
2.1.x and older in the `found_newest` return value).

  Type: Anchor
  
  Schema: [Anchor](/api/models/anchor.md)

- `include_anchor` (query, boolean, optional) - Whether a message with the specified ID matching the narrow
should be included.

**Changes**: New in Zulip 6.0 (feature level 155).

  Type: boolean
  
  default: true

- `anchor_date` (query, string, optional) - The date or datetime to use for finding the anchor message when `anchor` is
`date`. Accepted formats include ISO 8601 date-only strings
(e.g. `2005-04-18`) as well as full datetime strings
(e.g. `2005-04-18T12:34:56Z`). If only a date is provided, the datetime is set to
midnight (00:00) on that day in UTC. If no timezone is provided, UTC is
assumed.

**Changes**: New in Zulip 12.0 (feature level 445).

  Type: string

- `num_before` (query, integer, optional) - The number of messages with IDs less than the anchor to retrieve.
Required if `message_ids` is not provided.

  Type: integer
  
  minimum: 0

- `num_after` (query, integer, optional) - The number of messages with IDs greater than the anchor to retrieve.
Required if `message_ids` is not provided.

  Type: integer
  
  minimum: 0

- `narrow` (query, unknown, optional) - The narrow where you want to fetch the messages from. See how to
[construct a narrow](/api/construct-narrow).

Note that many narrows, including all that lack a `channel`, `channels`,
`stream`, or `streams` operator, search the user's personal message
history. See [searching shared
history](/help/search-for-messages#search-shared-history)
for details.

For example, if you would like to fetch messages from all public channels instead
of only the user's message history, then a specific narrow for
messages sent to all public channels can be used:
`{"operator": "channels", "operand": "public"}`.

Newly created bot users are not usually subscribed to any
channels, so bots using this API should either be
subscribed to appropriate channels or use a shared history
search narrow with this endpoint.

**Changes**: See [changes section](/api/construct-narrow#changes)
of search/narrow filter documentation.


- `client_gravatar` (query, boolean, optional) - Whether the client supports computing gravatars URLs. If
enabled, `avatar_url` will be included in the response only
if there is a Zulip avatar, and will be `null` for users who
are using gravatar as their avatar. This option
significantly reduces the compressed size of user data,
since gravatar URLs are long, random strings and thus do not
compress well. The `client_gravatar` field is set to `true` if
clients can compute their own gravatars.

**Changes**: The default value of this parameter was `false`
prior to Zulip 5.0 (feature level 92).

  Type: boolean
  
  default: true

- `apply_markdown` (query, boolean, optional) - If `true`, message content is returned in the rendered HTML
format. If `false`, message content is returned in the raw
Markdown-format text that user entered.

See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.

  Type: boolean
  
  default: true

- `use_first_unread_anchor` (query, boolean, optional) - Legacy way to specify `"anchor": "first_unread"` in Zulip 2.1.x and older.

Whether to use the (computed by the server) first unread message
matching the narrow as the `anchor`. Mutually exclusive with `anchor`.

**Changes**: Deprecated in Zulip 3.0 (feature level 1) and replaced by
`"anchor": "first_unread"`.

  Type: boolean
  
  default: false

- `message_ids` (query, unknown, optional) - A list of message IDs to fetch. The server will return messages corresponding to the
subset of the requested message IDs that exist and the current user has access to,
potentially filtered by the narrow (if that parameter is provided).

It is an error to pass this parameter as well as any of the parameters involved in
specifying a range of messages: `anchor`, `include_anchor`, `use_first_unread_anchor`,
`num_before`, and `num_after`.

**Changes**: New in Zulip 10.0 (feature level 300). Previously, there was
no way to request a specific set of messages IDs.


- `allow_empty_topic_name` (query, boolean, optional) - Whether the client supports processing the empty string as a topic in the
topic name fields in the returned data, including in returned edit_history data.

If `false`, the server will use the value of `realm_empty_topic_display_name`
found in the [`POST /register`](/api/register-queue) response instead of empty string
to represent the empty string topic in its response.

**Changes**: New in Zulip 10.0 (feature level 334). Previously, the empty string
was not a valid topic.

  Type: boolean
  
  default: false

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
    "anchor": 21,
    "found_newest": true,
    "found_anchor": true,
    "result": "success",
    "msg": "",
    "messages": [
      {
        "subject": "",
        "sender_realm_str": "zulip",
        "type": "private",
        "content": "<p>Security experts agree that relational algorithms are an interesting new topic in the field of networking, and scholars concur.</p>",
        "flags": [
          "read"
        ],
        "id": 16,
        "display_recipient": [
          {
            "id": 4,
            "is_mirror_dummy": false,
            "email": "hamlet@zulip.com",
            "full_name": "King Hamlet"
          },
          {
            "id": 5,
            "is_mirror_dummy": false,
            "email": "iago@zulip.com",
            "full_name": "Iago"
          },
          {
            "id": 8,
            "is_mirror_dummy": false,
            "email": "prospero@zulip.com",
            "full_name": "Prospero from The Tempest"
          }
        ],
        "content_type": "text/html",
        "is_me_message": false,
        "timestamp": 1527921326,
        "sender_id": 4,
        "sender_full_name": "King Hamlet",
        "recipient_id": 27,
        "topic_links": [],
        "client": "ZulipDataImport",
        "avatar_url": "https://secure.gravatar.com/avatar/6d8cad0fd00256e7b40691d27ddfd466?d=identicon&version=1",
        "submessages": [],
        "sender_email": "hamlet@zulip.com",
        "reactions": []
      },
      {
        "subject": "Verona3",
        "stream_id": 5,
        "sender_realm_str": "zulip",
        "type": "stream",
        "content": "<p>Wait, is this from the frontend js code or backend python code</p>",
        "flags": [
          "read"
        ],
        "id": 21,
        "display_recipient": "Verona",
        "content_type": "text/html",
        "is_me_message": false,
        "timestamp": 1527939746,
        "sender_id": 4,
        "sender_full_name": "King Hamlet",
        "recipient_id": 20,
        "topic_links": [],
        "client": "ZulipDataImport",
        "avatar_url": "https://secure.gravatar.com/avatar/6d8cad0fd00256e7b40691d27ddfd466?d=identicon&version=1",
        "submessages": [],
        "sender_email": "hamlet@zulip.com",
        "reactions": []
      }
    ]
  }
  ```
  
  - `result` (required)
    Type: any
  
  - `msg` (required)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `anchor` (optional)
    Type: integer
    
    The same `anchor` specified in the request (or the computed one, if
    `use_first_unread_anchor` is `true`).
    
    Only present if `message_ids` is not provided.
    
  
  - `found_newest` (optional)
    Type: boolean
    
    Whether the server promises that the `messages` list includes the very
    newest messages matching the narrow (used by clients that paginate their
    requests to decide whether there may be more messages to fetch).
    
  
  - `found_oldest` (optional)
    Type: boolean
    
    Whether the server promises that the `messages` list includes the very
    oldest messages matching the narrow (used by clients that paginate their
    requests to decide whether there may be more messages to fetch).
    
  
  - `found_anchor` (optional)
    Type: boolean
    
    Whether the anchor message is included in the
    response. If the message with the ID specified
    in the request does not exist, did not match
    the narrow, or was excluded via
    `"include_anchor": false`, this will be false.
    
  
  - `history_limited` (optional)
    Type: boolean
    
    Whether the message history was limited due to
    plan restrictions. This flag is set to `true`
    only when the oldest messages(`found_oldest`)
    matching the narrow is fetched.
    
  
  - `messages` (required)
    Type: Array<MessagesBase & any>
    
    An array of `message` objects.
    
    **Changes**: In Zulip 3.1 (feature level 26), the
    `sender_short_name` field was removed from message
    objects.
    
    
    Items:
      Type: MessagesBase & any
      
      allOf:
        Reference: [MessagesBase](/api/models/messagesbase.md); Type: MessagesBase
        
        Object containing details of the message.
        
      
        Type: any
        
        - `avatar_url` (optional)
          Type: any; nullable
        
        - `client` (optional)
          Type: any
        
        - `content` (optional)
          Type: any
        
        - `content_type` (optional)
          Type: any
        
        - `display_recipient` (optional)
          Type: any
        
        - `edit_history` (optional)
          Type: any
        
        - `id` (optional)
          Type: any
        
        - `is_me_message` (optional)
          Type: any
        
        - `last_edit_timestamp` (optional)
          Type: any
        
        - `last_moved_timestamp` (optional)
          Type: any
        
        - `reactions` (optional)
          Type: any
        
        - `recipient_id` (optional)
          Type: any
        
        - `sender_email` (optional)
          Type: any
        
        - `sender_full_name` (optional)
          Type: any
        
        - `sender_id` (optional)
          Type: any
        
        - `sender_realm_str` (optional)
          Type: any
        
        - `stream_id` (optional)
          Type: any
        
        - `subject` (optional)
          Type: any
        
        - `submessages` (optional)
          Type: any
        
        - `timestamp` (optional)
          Type: any
        
        - `topic_links` (optional)
          Type: any
        
        - `type` (optional)
          Type: any
        
        - `flags` (optional)
          Type: Array<string>
          
          The user's [message flags][message-flags] for the message.
          
          **Changes**: In Zulip 8.0 (feature level 224), the `wildcard_mentioned`
          flag was deprecated in favor of the `stream_wildcard_mentioned` and
          `topic_wildcard_mentioned` flags. The `wildcard_mentioned` flag exists
          for backwards compatibility with older clients and equals
          `stream_wildcard_mentioned || topic_wildcard_mentioned`. Clients
          supporting older server versions should treat this field as a previous
          name for the `stream_wildcard_mentioned` flag as topic wildcard mentions
          were not available prior to this feature level.
          
          [message-flags]: /api/update-message-flags#available-flags
          
          
          Items:
            Type: string
        
        - `match_content` (optional)
          Type: string
          
          Only present if keyword search was included among the narrow parameters.
          
          HTML content of a queried message that matches the narrow, with
          `<span class="highlight">` elements wrapping the matches for the
          search keywords.
          
        
        - `match_subject` (optional)
          Type: string
          
          Only present if keyword search was included among the narrow parameters.
          
          HTML-escaped topic of a queried message that matches the narrow, with
          `<span class="highlight">` elements wrapping the matches for the
          search keywords.
          
        
        Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/messages?anchor=43&include_anchor=false&anchor_date=2005-04-18T12%3A34%3A56Z&num_before=4&num_after=8&narrow=%5B%7B%22operand%22%3A%22Denmark%22%2C%22operator%22%3A%22channel%22%7D%5D&client_gravatar=false&apply_markdown=false&use_first_unread_anchor=true&message_ids=%5B1%2C2%2C3%5D&allow_empty_topic_name=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages?anchor=43&include_anchor=false&anchor_date=2005-04-18T12%3A34%3A56Z&num_before=4&num_after=8&narrow=%5B%7B%22operand%22%3A%22Denmark%22%2C%22operator%22%3A%22channel%22%7D%5D&client_gravatar=false&apply_markdown=false&use_first_unread_anchor=true&message_ids=%5B1%2C2%2C3%5D&allow_empty_topic_name=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/messages?anchor=43&include_anchor=false&anchor_date=2005-04-18T12%3A34%3A56Z&num_before=4&num_after=8&narrow=%5B%7B%22operand%22%3A%22Denmark%22%2C%22operator%22%3A%22channel%22%7D%5D&client_gravatar=false&apply_markdown=false&use_first_unread_anchor=true&message_ids=%5B1%2C2%2C3%5D&allow_empty_topic_name=true')
print(response.text)
```
