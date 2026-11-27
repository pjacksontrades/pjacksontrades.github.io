# Archive a channel

`DELETE /streams/{stream_id}`

[Archive the channel](/help/archive-a-channel) with the ID `stream_id`.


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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidChannelError](/api/models/invalidchannelerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the supplied channel does not exist:
  

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/streams/1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/streams/1', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/streams/1')
print(response.text)
```
