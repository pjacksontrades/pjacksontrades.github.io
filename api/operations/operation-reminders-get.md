# Get reminders

`GET /reminders`

Fetch all [reminders](/help/schedule-a-reminder) for the
current user.

Reminders are messages the user has scheduled to be sent in the
future to themself.

**Changes**: New in Zulip 11.0 (feature level 399).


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
    "reminders": [
      {
        "reminder_id": 27,
        "to": [
          6
        ],
        "type": "private",
        "content": "Hi",
        "rendered_content": "<p>Hi</p>",
        "scheduled_delivery_timestamp": 1681662420,
        "failed": false,
        "reminder_target_message_id": 42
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
  
  - `reminders` (optional)
    Type: Array<Reminder>
    
    Returns all of the current user's undelivered reminders,
    ordered by `scheduled_delivery_timestamp` (ascending).
    
    
    Items:
      Reference: [Reminder](/api/models/reminder.md); Type: Reminder
      
      Object containing details of the scheduled message.
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/reminders'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/reminders', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/reminders')
print(response.text)
```
