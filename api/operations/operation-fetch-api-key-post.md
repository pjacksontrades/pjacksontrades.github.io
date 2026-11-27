# Fetch an API key (production)

`POST /fetch_api_key`

This API endpoint is used by clients such as the Zulip mobile and
terminal apps to implement password-based authentication. Given the
user's Zulip login credentials, it returns a Zulip API key that the client
can use to make requests as the user.

This endpoint is only useful for Zulip servers/organizations with
EmailAuthBackend or LDAPAuthBackend enabled.

The Zulip mobile apps also support SSO/social authentication (GitHub
auth, Google auth, SAML, etc.) that does not use this endpoint. Instead,
the mobile apps reuse the web login flow passing the `mobile_flow_otp` in
a webview, and the credentials are returned to the app (encrypted) via a redirect
to a `zulip://` URL.

!!! warn ""

    **Note:** If you signed up using passwordless authentication and
    never had a password, you can [reset your password](/help/change-your-password).

See the [API keys](/api/api-keys) documentation for more details
on how to download an API key manually.

In a [Zulip development environment](https://zulip.readthedocs.io/en/latest/development/overview.html),
see also [the unauthenticated variant](/api/dev-fetch-api-key).


Authentication: no security requirement declared for this operation.

Request body: application/x-www-form-urlencoded (required)

Type: object

- `username` (required)
  Type: string
  
  The username to be used for authentication (typically, the email
  address, but depending on configuration, it could be an LDAP username).
  
  See the `require_email_format_usernames` parameter documented in
  [GET /server_settings](/api/get-server-settings) for details.
  
  
  Example:
  
  ```json
  "iago@zulip.com"
  ```

- `password` (required)
  Type: string
  
  The user's Zulip password (or LDAP password, if LDAP authentication is in use).
  
  
  Example:
  
  ```json
  "abcd1234"
  ```

Responses:

- 200: Valid credentials the client can use to access the Zulip API:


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
curl -X POST 'https://example.zulipchat.com/api/v1/fetch_api_key' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'username=iago%40zulip.com&password=abcd1234'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/fetch_api_key', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'username=iago%40zulip.com&password=abcd1234',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/fetch_api_key',
    data='username=iago%40zulip.com&password=abcd1234'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
