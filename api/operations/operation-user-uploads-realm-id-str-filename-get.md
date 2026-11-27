# Get public temporary URL for an uploaded file

`GET /user_uploads/{realm_id_str}/{filename}`

Get a temporary URL for access to an [uploaded file](/api/upload-file)
that doesn't require authentication.

The `SIGNED_ACCESS_TOKEN_VALIDITY_IN_SECONDS` server setting controls
the valid length of time for temporary access, which generally is set
to a default of 60 seconds. Consumers of this API are expected to
immediately request the URL that it returns, and should not store it
in any way.

**Changes**: New in Zulip 3.0 (feature level 1).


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
    "url": "/user_uploads/temporary/322F32632F39765378464E4C63306D3961396F4970705A4D74424565432F7A756C69702E7478743A316A5053616A3A3938625F44393446466D37357254315F4F414C425A4553464F6A55"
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
    
    A temporary URL that can be used to access the uploaded file
    without Zulip's normal API authentication.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/user_uploads/1/4e%2Fm2A3MSqFnWRLUf9SaPzQ0Up_%2Fzulip.txt'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_uploads/1/4e%2Fm2A3MSqFnWRLUf9SaPzQ0Up_%2Fzulip.txt', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/user_uploads/1/4e%2Fm2A3MSqFnWRLUf9SaPzQ0Up_%2Fzulip.txt')
print(response.text)
```
