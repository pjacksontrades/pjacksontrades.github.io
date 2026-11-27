# Create Nextcloud Talk video call

`POST /calls/nextcloud_talk/create`

Create a video call URL for a Nextcloud Talk video call. Requires
[Nextcloud Talk](/integrations/nextcloud-talk) to be configured on the
Zulip server.

**Changes**: New in Zulip 12.0 (feature level 465).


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

- `room_name` (required)
  Type: string
  
  Room name for the Nextcloud Talk conversation.
  
  
  Example:
  
  ```json
  "#Test > team check-in"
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
    "result": "success",
    "url": "https://nextcloud.example.com/index.php/call/abc123xyz"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `url` (optional)
    Type: string
    
    The URL for the Nextcloud Talk conversation.
    
    
    Example:
    
    ```json
    "https://nextcloud.example.com/index.php/call/abc123xyz"
    ```
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/calls/nextcloud_talk/create' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'room_name=%23Test%20%3E%20team%20check-in'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/calls/nextcloud_talk/create', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'room_name=%23Test%20%3E%20team%20check-in',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/calls/nextcloud_talk/create',
    data='room_name=%23Test%20%3E%20team%20check-in'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
