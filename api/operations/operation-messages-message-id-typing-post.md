# Set "typing" status for message editing

`POST /messages/{message_id}/typing`

Notify other users whether the current user is editing a message.

Typing notifications for editing messages follow the same protocol as
[set-typing-status](/api/set-typing-status), see that endpoint for
details.

**Changes**: Before Zulip 10.0 (feature level 361), the endpoint was
named `/message_edit_typing` with `message_id` a required parameter in
the request body. Clients are recommended to start using sending these
typing notifications starting from this feature level.

New in Zulip 10.0 (feature level 351). Previously, typing notifications were
not available when editing messages.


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

Request body: application/x-www-form-urlencoded (required)

Type: object

- `op` (required)
  Type: string
  
  Whether the user has started (`"start"`) or stopped (`"stop"`) editing.
  
  
  enum: ["start","stop"]
  
  Example:
  
  ```json
  "start"
  ```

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

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/messages/48/typing' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'op=start'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/48/typing', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'op=start',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/messages/48/typing',
    data='op=start'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
