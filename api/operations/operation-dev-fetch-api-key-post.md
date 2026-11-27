# Fetch an API key (development only)

`POST /dev_fetch_api_key`

For easy testing of mobile apps and other clients and against Zulip
development servers, we support fetching a Zulip API key for any user
on the development server without authentication (so that they can
implement analogues of the one-click login process available for Zulip
development servers on the web).

!!! warn ""

    **Note:** This endpoint is only available on Zulip development
    servers; for obvious security reasons it will always return an error
    in a Zulip production server.


Authentication: no security requirement declared for this operation.

Request body: application/x-www-form-urlencoded (required)

Type: object

- `username` (required)
  Type: string
  
  The email address for the user that owns the API key.
  
  
  Example:
  
  ```json
  "iago@zulip.com"
  ```

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [ApiKeyResponse](/api/models/apikeyresponse.md)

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
    "api_key": "gjA04ZYcqXKalvYMA8OeXSfzUOLrtbZv",
    "email": "iago@zulip.com",
    "msg": "",
    "result": "success",
    "user_id": 5
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `api_key` (required)
    Type: string
    
    The API key that can be used to authenticate as the requested user.
    
  
  - `email` (required)
    Type: string
    
    The email address of the user who owns the API key.
    
  
  - `user_id` (optional)
    Type: integer
    
    The unique ID of the user who owns the API key.
    
    **Changes**: New in Zulip 7.0 (feature level 171).
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/dev_fetch_api_key' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'username=iago%40zulip.com'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/dev_fetch_api_key', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'username=iago%40zulip.com',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/dev_fetch_api_key',
    data='username=iago%40zulip.com'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
