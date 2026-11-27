# Check if messages match a narrow

`GET /messages/matches_narrow`

Check whether a set of messages match a [narrow](/api/construct-narrow).

For many common narrows (e.g. a topic), clients can write an efficient
client-side check to determine whether a newly arrived message belongs
in the view.

This endpoint is designed to allow clients to handle more complex narrows
for which the client does not (or in the case of full-text search, cannot)
implement this check.

The format of the `match_subject` and `match_content` objects is designed
to match those returned by the [`GET /messages`](/api/get-messages#response)
endpoint, so that a client can splice these fields into a `message` object
received from [`GET /events`](/api/get-events#message) and end up with an
extended message object identical to how a [`GET /messages`](/api/get-messages)
request for the current narrow would have returned the message.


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

- `msg_ids` (query, unknown, required) - List of IDs for the messages to check.

- `narrow` (query, unknown, required) - A structure defining the narrow to check against. See how to
[construct a narrow](/api/construct-narrow).

**Changes**: See [changes section](/api/construct-narrow#changes)
of search/narrow filter documentation.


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
    "messages": {
      "31": {
        "match_content": "<p><a href=\"http://foo.com\" target=\"_blank\" title=\"http://foo.com\">http://foo.com</a></p>",
        "match_subject": "test_topic"
      }
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `messages` (optional)
    Type: object
    
    A dictionary with a key for each queried message that matches the narrow,
    with message IDs as keys and search rendering data as values.
    
    
    Additional properties: 
      Type: object
      
      `message_id`: The ID of the message that matches the narrow. No record will be returned
      for queried messages that do not match the narrow.
      
      
      - `match_content` (optional)
        Type: string
        
        HTML content of a queried message that matches the narrow. If the
        narrow is a search narrow, `<span class="highlight">` elements
        will be included, wrapping the matches for the search keywords.
        
      
      - `match_subject` (optional)
        Type: string
        
        HTML-escaped topic of a queried message that matches the narrow. If the
        narrow is a search narrow, `<span class="highlight">` elements
        will be included wrapping the matches for the search keywords.
        
      
      Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/messages/matches_narrow?msg_ids=%5B31%2C32%5D&narrow=%5B%7B%22operator%22%3A%22has%22%2C%22operand%22%3A%22link%22%7D%5D'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/matches_narrow?msg_ids=%5B31%2C32%5D&narrow=%5B%7B%22operator%22%3A%22has%22%2C%22operand%22%3A%22link%22%7D%5D', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/messages/matches_narrow?msg_ids=%5B31%2C32%5D&narrow=%5B%7B%22operator%22%3A%22has%22%2C%22operand%22%3A%22link%22%7D%5D')
print(response.text)
```
