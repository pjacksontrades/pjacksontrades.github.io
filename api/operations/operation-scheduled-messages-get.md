# Get scheduled messages

`GET /scheduled_messages`

Fetch all [scheduled messages](/help/schedule-a-message) for
the current user.

Scheduled messages are messages the user has scheduled to be
sent in the future via the send later feature.

**Changes**: New in Zulip 7.0 (feature level 173).


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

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
    "scheduled_messages": [
      {
        "scheduled_message_id": 27,
        "to": 14,
        "type": "stream",
        "content": "Hi",
        "rendered_content": "<p>Hi</p>",
        "topic": "Introduction",
        "scheduled_delivery_timestamp": 1681662420,
        "failed": false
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
  
  - `scheduled_messages` (optional)
    Type: Array<ScheduledMessage>
    
    Returns all of the current user's undelivered scheduled
    messages, ordered by `scheduled_delivery_timestamp`
    (ascending).
    
    
    Items:
      Reference: [ScheduledMessage](/api/models/scheduledmessage.md); Type: ScheduledMessageBase & any
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/scheduled_messages'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/scheduled_messages', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/scheduled_messages')
print(response.text)
```
