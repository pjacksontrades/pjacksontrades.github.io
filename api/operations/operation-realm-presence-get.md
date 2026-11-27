# Get presence of all users

`GET /realm/presence`

Get the presence information of all the users in an organization.

If the `CAN_ACCESS_ALL_USERS_GROUP_LIMITS_PRESENCE` server-level
setting is set to `true`, presence information of only accessible
users are returned.

Complete Zulip apps are recommended to fetch presence
information when they post their own state using the [`POST
/presence`](/api/update-presence) API endpoint.


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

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
    "presences": {
      "iago@zulip.com": {
        "website": {
          "client": "website",
          "pushable": false,
          "status": "active",
          "timestamp": 1656958485
        },
        "aggregated": {
          "client": "website",
          "status": "active",
          "timestamp": 1656958485
        }
      }
    },
    "result": "success",
    "server_timestamp": 1656958539.6287155
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `server_timestamp` (optional)
    Type: number
    
    The time when the server fetched the `presences` data included
    in the response.
    
  
  - `presences` (optional)
    Type: object
    
    A dictionary where each entry describes the presence details
    of a user in the Zulip organization.
    
    
    Additional properties: 
      Type: object
      
      `{user_email}`: Object containing the details of a user's presence.
      The object's key is the user's Zulip API email.
      
      
      Additional properties: 
        Reference: [LegacyPresenceFormat](/api/models/legacypresenceformat.md); Type: LegacyPresenceFormat
        
        `{client_name}` or `"aggregated"`: Object containing the details of the user's
        presence.
        
        **Changes**: Starting with Zulip 7.0 (feature level 178), this will always
        contain two keys, `"website"` and `"aggregated"`, with identical data. The
        server no longer stores which client submitted presence updates.
        
        Previously, the `{client_name}` keys for these objects were the names of the
        different clients where the user was logged in, for example `website` or
        `ZulipDesktop`.
        
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/realm/presence'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/presence', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/realm/presence')
print(response.text)
```
