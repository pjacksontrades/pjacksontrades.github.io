# Test welcome bot custom message

`POST /realm/test_welcome_bot_custom_message`

Sends a test Welcome Bot custom message to the acting administrator.
This allows administrators to preview how the custom welcome message will
appear when received by new users upon joining the organization.

**Changes**: New in Zulip 11.0 (feature level 416).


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

- `welcome_message_custom_text` (required)
  Type: string
  
  Custom message text, in Zulip Markdown format, to be used for
  this test message.
  
  Maximum length is 8000 Unicode code points.
  
  
  maxLength: 8000
  
  Example:
  
  ```json
  "Welcome to Zulip! We're excited to have you on board."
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
    "result": "success",
    "msg": "",
    "message_id": 1
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `message_id` (optional)
    Type: integer
    
    The message_id of the test welcome bot custom message.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/realm/test_welcome_bot_custom_message' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'welcome_message_custom_text=Welcome%20to%20Zulip%21%20We%27re%20excited%20to%20have%20you%20on%20board.'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/test_welcome_bot_custom_message', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'welcome_message_custom_text=Welcome%20to%20Zulip%21%20We%27re%20excited%20to%20have%20you%20on%20board.',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/realm/test_welcome_bot_custom_message',
    data='welcome_message_custom_text=Welcome%20to%20Zulip%21%20We%27re%20excited%20to%20have%20you%20on%20board.'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
