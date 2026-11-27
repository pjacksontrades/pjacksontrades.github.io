# Get a message's edit history

`GET /messages/{message_id}/history`

Fetch the message edit history of a previously edited message.

Note that edit history may be disabled in some organizations; see the
[Zulip help center documentation on editing messages][edit-settings].

[edit-settings]: /help/view-a-messages-edit-history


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

- `allow_empty_topic_name` (query, boolean, optional) - Whether the topic names i.e. `topic` and `prev_topic` fields in
the `message_history` objects returned can be empty string.

If `false`, the value of `realm_empty_topic_display_name`
found in the [`POST /register`](/api/register-queue) response is
returned replacing the empty string as the topic name.

**Changes**: New in Zulip 10.0 (feature level 334).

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
    "message_history": [
      {
        "content": "Hello!",
        "topic": "party at my houz",
        "rendered_content": "<p>Hello!</p>",
        "timestamp": 1530129122,
        "user_id": 5
      },
      {
        "topic": "party at my house",
        "content": "Howdy!",
        "prev_content": "Hello!",
        "rendered_content": "<p>Howdy!</p>",
        "user_id": 5,
        "prev_rendered_content": "<p>Hello!</p>",
        "content_html_diff": "<div><p><span class=\"highlight_text_inserted\">Howdy!</span></p> <p><span class=\"highlight_text_deleted\">Hello!</span></p></div>",
        "prev_topic": "party at my houz",
        "timestamp": 1530129134
      }
    ],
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
  
  - `message_history` (optional)
    Type: Array<object>
    
    A chronologically sorted, oldest to newest, array
    of `snapshot` objects, each one with the values of
    the message after the edit.
    
    
    Items:
      Type: object
      
      - `topic` (optional)
        Type: string
        
        The topic of the message immediately
        after this edit event.
        
      
      - `prev_topic` (optional)
        Type: string
        
        Only present if message's topic was edited.
        
        The topic of the message immediately
        prior to this edit event.
        
      
      - `stream` (optional)
        Type: integer
        
        Only present if message's channel was edited.
        
        The ID of the channel containing the message
        immediately after this edit event.
        
        **Changes**: New in Zulip 5.0 (feature level 118).
        
      
      - `prev_stream` (optional)
        Type: integer
        
        Only present if message's channel was edited.
        
        The ID of the channel containing the message immediately
        prior to this edit event.
        
        **Changes**: New in Zulip 3.0 (feature level 1).
        
      
      - `content` (optional)
        Type: string
        
        The raw [Zulip-flavored Markdown](/help/format-your-message-using-markdown) content of the message
        immediately after this edit event.
        
      
      - `rendered_content` (optional)
        Type: string
        
        The rendered HTML representation of `content`.
        
        See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
        
      
      - `prev_content` (optional)
        Type: string
        
        Only present if message's content was edited.
        
        The raw [Zulip-flavored Markdown](/help/format-your-message-using-markdown) content of the message immediately
        prior to this edit event.
        
      
      - `prev_rendered_content` (optional)
        Type: string
        
        Only present if message's content was edited.
        
        The rendered HTML representation of `prev_content`.
        
        See [Markdown message formatting](/api/message-formatting) for details on Zulip's HTML format.
        
      
      - `user_id` (optional)
        Type: integer; nullable
        
        The ID of the user that made the edit.
        
        Will be `null` only for edit history
        events predating March 2017.
        
        Clients can display edit history events where this
        is `null` as modified by either the sender (for content
        edits) or an unknown user (for topic edits).
        
      
      - `content_html_diff` (optional)
        Type: string
        
        Only present if message's content was edited.
        
        An HTML diff between this version of the message
        and the previous one.
        
      
      - `timestamp` (optional)
        Type: integer
        
        The UNIX timestamp for this edit.
        
      
      Additional properties: false
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidMessageError](/api/models/invalidmessageerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the specified message does not exist:
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/messages/43/history?allow_empty_topic_name=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/43/history?allow_empty_topic_name=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/messages/43/history?allow_empty_topic_name=true')
print(response.text)
```
