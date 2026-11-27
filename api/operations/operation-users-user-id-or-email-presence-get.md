# Get a user's presence

`GET /users/{user_id_or_email}/presence`

Get the presence status for a specific user.

This endpoint is most useful for embedding data about a user's
presence status in other sites (e.g. an employee directory). Full
Zulip clients like mobile/desktop apps will want to use the [main
presence endpoint](/api/get-presence), which returns data for all
active users in the organization, instead.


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

- `user_id_or_email` (path, string, required) - The ID or Zulip API email address of the user whose presence you want to fetch.

**Changes**: New in Zulip 4.0 (feature level 43). Previous versions only supported
identifying the user by Zulip API email.

  Type: string

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Example:

```json
{
  "msg": "",
  "server_timestamp": 1656958540.123,
  "presence": {
    "active_timestamp": 1656958520,
    "idle_timestamp": 1656958530,
    "website": {
      "status": "active",
      "timestamp": 1656958520
    },
    "aggregated": {
      "status": "active",
      "timestamp": 1656958520
    }
  },
  "result": "success"
}
```

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: any
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `server_timestamp` (optional)
    Type: number
    
    The time when the server fetched the `presence` data
    included in the response. Matches the similar field
    in other presence responses.
    
    **Changes**: New in Zulip 12.0 (feature level 497).
    
  
  - `presence` (optional)
    Type: object
    
    An object containing the presence details for the user.
    
    The object contains both the modern format fields
    (`active_timestamp` and `idle_timestamp`) and the legacy
    format fields (`website` and `aggregated` dictionaries,
    which contain a timestamp and a status string). New
    integrations should use the modern fields; the legacy
    fields are retained for backwards compatibility.
    
    **Changes**: In Zulip 12.0 (feature level 497),
    the `website` and `aggregated` legacy dictionaries were
    restored alongside the modern fields, for backwards
    compatibility with integrations written against earlier
    versions of the API.
    
    In Zulip 12.0 (feature level 487), the `active_timestamp`
    and `idle_timestamp` fields were added to this object, and
    the `website` and `aggregated` dictionaries were
    temporarily removed.
    
    
    - `active_timestamp` (optional)
      Type: integer
      
      The UNIX timestamp of the last time a client connected
      to Zulip reported that the user was actually present.
      
    
    - `idle_timestamp` (optional)
      Type: integer
      
      The UNIX timestamp of the last time the user had a
      client connected to Zulip, including idle clients.
      
    
    - `website` (required)
      Type: object
      
      Presence details for the user in the legacy format.
      Starting with Zulip 7.0 (feature level 178), the
      `website` and `aggregated` dictionaries always contain
      identical data, since the server no longer stores which
      client submitted presence updates.
      
      
      - `status` (optional)
        Type: string
        
        The status of the user. Will be either `"idle"` or
        `"active"`.
        
        
        enum: ["idle","active"]
      
      - `timestamp` (optional)
        Type: integer
        
        The UNIX timestamp of when the user's presence data
        was last updated.
        
      
      Additional properties: false
    
    - `aggregated` (required)
      Type: object
      
      Presence details for the user in the legacy format.
      Unlike `website`, the `status` will be `"offline"` if
      the most recent presence update is older than the
      server's offline threshold.
      
      
      - `status` (optional)
        Type: string
        
        The status of the user. Will be either `"idle"`,
        `"active"`, or `"offline"`.
        
        
        enum: ["idle","active","offline"]
      
      - `timestamp` (optional)
        Type: integer
        
        The UNIX timestamp of when the user's presence data
        was last updated.
        
      
      Additional properties: false
    
    Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/iago%40zulip.com/presence'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/iago%40zulip.com/presence', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/iago%40zulip.com/presence')
print(response.text)
```
