# Fetch an API key (JWT)

`POST /jwt/fetch_api_key`

This API endpoint is used by clients to implement JSON Web Token
(JWT) authentication. Given a JWT identifying a Zulip user, it
returns a Zulip API key that the client can use to make requests
as the user.

!!! warn ""

    **Note:** This endpoint is only useful for Zulip servers/organizations
    with [JSON web token authentication][prod-jwt-auth] enabled.

See the [API keys](/api/api-keys) documentation for more details
on how to manage API keys manually.

**Changes**: New in Zulip 7.0 (feature level 160).

[prod-jwt-auth]: https://zulip.readthedocs.io/en/latest/production/authentication-methods.html#json-web-tokens-jwt


Authentication: no security requirement declared for this operation.

Request body: application/x-www-form-urlencoded (required)

Type: object

- `token` (required)
  Type: string
  
  A JSON Web Token for the target user.
  
  The token payload must contain a custom `email` claim with the target
  user's email address, e.g., `{"email": "<target user email>"}`.
  
  
  Example:
  
  ```json
  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImhhbWxldEB6dWxpcC5jb20ifQ.EsHxSVt54zPR-ywgPH54TB1FYmrGKsfq7hsQEhp_9w0"
  ```

- `include_profile` (optional)
  Type: boolean
  
  Whether to include a `user` object containing the target
  user's profile details in the response.
  
  
  default: false
  
  Example:
  
  ```json
  false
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
    "api_key": "gjA04ZYcqXKalvYMA8OeXSfzUOLrtbZv",
    "email": "hamlet@zulip.com",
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
  
  - `api_key` (required)
    Type: string
    
    The API key that can be used to authenticate as the requested user.
    
  
  - `email` (required)
    Type: string
    
    The email address of the user who owns the API key.
    
  
  - `user` (optional)
    Type: UserBase & any
    
    Only present if `include_profile` parameter was set to `true`.
    
    A dictionary with data on the target user.
    
    
    allOf:
      Reference: [UserBase](/api/models/userbase.md); Type: UserBase
      
      A dictionary containing basic data on a given Zulip user.
      
      **Changes**: Removed `is_billing_admin` field in Zulip 10.0 (feature level 363), as it was
      replaced by the `can_manage_billing_group` realm setting.
      
    
      Type: any
      
      - `user_id` (optional)
        Type: any
      
      - `delivery_email` (optional)
        Type: any; nullable
      
      - `email` (optional)
        Type: any
      
      - `full_name` (optional)
        Type: any
      
      - `date_joined` (optional)
        Type: any
      
      - `is_active` (optional)
        Type: any
      
      - `is_owner` (optional)
        Type: any
      
      - `is_admin` (optional)
        Type: any
      
      - `is_guest` (optional)
        Type: any
      
      - `is_bot` (optional)
        Type: any
      
      - `bot_type` (optional)
        Type: any; nullable
      
      - `bot_owner_id` (optional)
        Type: any; nullable
      
      - `role` (optional)
        Type: any
      
      - `timezone` (optional)
        Type: any
      
      - `avatar_url` (optional)
        Type: any; nullable
      
      - `avatar_version` (optional)
        Type: any
      
      - `is_imported_stub` (optional)
        Type: any
      
      Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/jwt/fetch_api_key' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImhhbWxldEB6dWxpcC5jb20ifQ.EsHxSVt54zPR-ywgPH54TB1FYmrGKsfq7hsQEhp_9w0&include_profile=false'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/jwt/fetch_api_key', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImhhbWxldEB6dWxpcC5jb20ifQ.EsHxSVt54zPR-ywgPH54TB1FYmrGKsfq7hsQEhp_9w0&include_profile=false',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/jwt/fetch_api_key',
    data='token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImhhbWxldEB6dWxpcC5jb20ifQ.EsHxSVt54zPR-ywgPH54TB1FYmrGKsfq7hsQEhp_9w0&include_profile=false'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
