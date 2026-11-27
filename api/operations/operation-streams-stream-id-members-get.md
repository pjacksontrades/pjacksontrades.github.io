# Get channel subscribers

`GET /streams/{stream_id}/members`

Get all users subscribed to a channel.

**Changes**: Before Zulip 12.0 (feature level 480), this
endpoint was not supported for archived channels.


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

- `stream_id` (path, integer, required) - The ID of the channel to access.

  Type: integer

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
    "subscribers": [
      11,
      26
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `subscribers` (optional)
    Type: Array<integer>
    
    A list containing the IDs of all active users who are subscribed
    to the channel.
    
    
    Items:
      Type: integer
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidChannelError](/api/models/invalidchannelerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the requested channel does not exist,
  or where the user does not have permission to access the target channel:
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/streams/1/members'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/streams/1/members', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/streams/1/members')
print(response.text)
```
