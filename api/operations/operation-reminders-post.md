# Create a message reminder

`POST /reminders`

Schedule a reminder to be sent to the current user at the specified time. The reminder will link the relevant message.

**Changes**: New in Zulip 11.0 (feature level 381).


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

- `message_id` (optional)
  Type: integer
  
  The ID of the previously sent message to reference in the reminder message.
  
  
  Example:
  
  ```json
  1
  ```

- `scheduled_delivery_timestamp` (optional)
  Type: integer
  
  The UNIX timestamp for when the reminder will be sent,
  in UTC seconds.
  
  
  Example:
  
  ```json
  5681662420
  ```

- `note` (optional)
  Type: string
  
  A note associated with the reminder shown in the Notification Bot message.
  
  **Changes**: New in Zulip 11.0 (feature level 415).
  
  
  Example:
  
  ```json
  "This is a reminder note."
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
    "reminder_id": 42,
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `reminder_id` (optional)
    Type: integer
    
    Unique ID of the scheduled message reminder.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/reminders' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'message_id=1&scheduled_delivery_timestamp=5681662420&note=This%20is%20a%20reminder%20note.'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/reminders', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'message_id=1&scheduled_delivery_timestamp=5681662420&note=This%20is%20a%20reminder%20note.',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/reminders',
    data='message_id=1&scheduled_delivery_timestamp=5681662420&note=This%20is%20a%20reminder%20note.'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
