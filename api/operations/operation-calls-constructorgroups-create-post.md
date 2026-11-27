# Create Constructor Groups video call

`POST /calls/constructorgroups/create`

Create a video call URL for a Constructor Groups video call.
Requires [Constructor Groups](/integrations/constructor-groups)
to be configured on the Zulip server.

**Changes**: New in Zulip 12.0 (feature level 460).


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
    "msg": "",
    "result": "success",
    "url": "https://example.constructor.app/groups/room/room-123"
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
    
    The URL for the Constructor Groups video call.
    
    
    Example:
    
    ```json
    "https://example.constructor.app/groups/room/room-123"
    ```
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/calls/constructorgroups/create'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/calls/constructorgroups/create', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/calls/constructorgroups/create')
print(response.text)
```
