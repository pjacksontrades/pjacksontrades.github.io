# List users (development only)

`GET /dev_list_users`

Get a list of all, non-bot users in a [Zulip development
server](https://zulip.readthedocs.io/en/latest/development/overview.html).
This endpoint is used by mobile developers to fetch users for the
development login flow.

!!! warn ""

    **Note:** This endpoint is only available on Zulip development
    servers; for obvious security reasons it will always return an error
    in a Zulip production server.


Authentication: no security requirement declared for this operation.

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & object

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: object
  
  Example:
  
  ```json
  {
    "msg": "",
    "result": "success",
    "direct_admins": [
      {
        "email": "iago@zulip.com",
        "realm_url": "http://localhost:9991"
      }
    ],
    "direct_users": [
      {
        "email": "hamlet@zulip.com",
        "realm_url": "http://localhost:9991"
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `direct_admins` (optional)
    Type: Array<object>
    
    A list of administrators in the development server.
    
    
    Items:
      Type: object
      
      - `email` (optional)
        Type: string
        
        The email of the dev admin user.
        
      
      - `realm_url` (optional)
        Type: string
        
        The URL of the dev admin user's organization.
        
      
      Additional properties: false
  
  - `direct_users` (optional)
    Type: Array<object>
    
    A list of non-admin users in the development server.
    
    
    Items:
      Type: object
      
      - `email` (optional)
        Type: string
        
        The email of the dev user.
        
      
      - `realm_url` (optional)
        Type: string
        
        The URL of the dev user's organization.
        
      
      Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/dev_list_users'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/dev_list_users', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/dev_list_users')
print(response.text)
```
