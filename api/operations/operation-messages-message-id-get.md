# Fetch a single message

`GET /messages/{message_id}`

Given a message ID, return the message object.

Additionally, a `raw_content` field is included. This field is
useful for clients that primarily work with HTML-rendered
messages but might need to occasionally fetch the message's
raw [Zulip-flavored Markdown](/help/format-your-message-using-markdown) (e.g. for [view
source](/help/view-the-markdown-source-of-a-message) or
prefilling a message edit textarea).

**Changes**: Before Zulip 5.0 (feature level 120), this
endpoint only returned the `raw_content` field.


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

- `apply_markdown` (query, boolean, optional) - If `true`, message content is returned in the rendered HTML
format. If `false`, message content is returned in the raw
[Zulip-flavored Markdown format](/help/format-your-message-using-markdown) text that user entered.

**Changes**: New in Zulip 5.0 (feature level 120).

  Type: boolean
  
  default: true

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
    "raw_content": "**Don't** forget your towel!",
    "result": "success",
    "msg": "",
    "message": {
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
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `raw_content` (optional)
    Type: string
    
    The raw Markdown content of the message.
    
    See the help center article on [message formatting](/help/format-your-message-using-markdown) for details on Zulip-flavored Markdown.
    
    **Deprecated** and to be removed once no longer required for
    legacy clients. Modern clients should prefer passing
    `"apply_markdown": false` to request raw message content.
    
    
    deprecated: true
  
  - `message` (optional)
    Type: MessagesBase & any
    
    An object containing details of the message.
    
    **Changes**: New in Zulip 5.0 (feature level 120).
    
    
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
      
      Additional properties: false
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidMessageError](/api/models/invalidmessageerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the specified message does not exist or it
  is not visible to the user making the query (e.g. it was a direct message
  between two other users):
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/messages/43?apply_markdown=false&allow_empty_topic_name=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/43?apply_markdown=false&allow_empty_topic_name=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/messages/43?apply_markdown=false&allow_empty_topic_name=true')
print(response.text)
```
