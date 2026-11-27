# Remove a default channel

`DELETE /default_streams`

Remove a channel from the set of [default channels][default-channels]
for new users joining the organization.

[default-channels]: /help/set-default-channels-for-new-users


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

- `stream_id` (required)
  Type: integer
  
  The ID of the target channel.
  
  
  Example:
  
  ```json
  10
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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidChannelError](/api/models/invalidchannelerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for when an invalid channel ID is passed:
  

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/default_streams' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'stream_id=10'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/default_streams', {
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'stream_id=10',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete(
    'https://example.zulipchat.com/api/v1/default_streams',
    data='stream_id=10'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
