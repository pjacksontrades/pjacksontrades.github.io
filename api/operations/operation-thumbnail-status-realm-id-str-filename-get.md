# Check thumbnail status

`GET /thumbnail/status/{realm_id_str}/{filename}`

Check whether a thumbnail exists for a specific file uploaded by a user.
This endpoint is intended to be polled by clients to determine when
thumbnail generation is complete.

**Changes**: New in Zulip 12.0 (feature level 479).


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

- `realm_id_str` (path, integer, required) - The realm ID component of the file's `path_id`. If the `path_id` is
`1/4e/m2A3MSqFnWRLUf9SaPzQ0Up_/zulip.txt`, the `realm_id_str` would be `1`.

  Type: integer

- `filename` (path, string, required) - The file path component of the file's `path_id` (everything
after the first `/`). If the `path_id` is
`1/4e/m2A3MSqFnWRLUf9SaPzQ0Up_/zulip.txt`, the `filename`
would be `4e/m2A3MSqFnWRLUf9SaPzQ0Up_/zulip.txt`.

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
    "has_thumbnail": true
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `has_thumbnail` (required)
    Type: boolean
    
    A boolean indicating whether the thumbnail exists.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/thumbnail/status/1/4e%2Fm2A3MSqFnWRLUf9SaPzQ0Up_%2Fzulip.txt'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/thumbnail/status/1/4e%2Fm2A3MSqFnWRLUf9SaPzQ0Up_%2Fzulip.txt', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/thumbnail/status/1/4e%2Fm2A3MSqFnWRLUf9SaPzQ0Up_%2Fzulip.txt')
print(response.text)
```
