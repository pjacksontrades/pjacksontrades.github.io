# Get channel ID

`GET /get_stream_id`

Get the unique ID of a given channel.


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

- `stream` (query, string, required) - The name of the channel to access.

  Type: string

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
    "stream_id": 15
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `stream_id` (optional)
    Type: integer
    
    The ID of the given channel.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the supplied channel does not exist:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Invalid channel name 'nonexistent'",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/get_stream_id?stream=Denmark'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/get_stream_id?stream=Denmark', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/get_stream_id?stream=Denmark')
print(response.text)
```
