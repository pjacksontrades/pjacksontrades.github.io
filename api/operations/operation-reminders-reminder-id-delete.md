# Delete a reminder

`DELETE /reminders/{reminder_id}`

Delete, and therefore cancel sending, a previously [scheduled
reminder](/help/schedule-a-reminder).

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

Parameters:

- `reminder_id` (path, integer, required) - The ID of the reminder to delete.

This is different from the unique ID that the message would have
after being sent.

  Type: integer

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [JsonSuccess](/api/models/jsonsuccess.md)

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
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  Additional properties: false

- 404: Not Found.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for when no reminder exists
  with the provided ID:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "result": "error",
    "msg": "Reminder does not exist"
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/reminders/1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/reminders/1', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/reminders/1')
print(response.text)
```
