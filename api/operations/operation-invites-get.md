# Get all invitations

`GET /invites`

Fetch all unexpired [invitations](/help/invite-new-users) (i.e. email
invitations and reusable invitation links) that can be managed by the user.

Note that administrators can manage invitations that were created by other users.

**Changes**: Prior to Zulip 8.0 (feature level 209), non-admin users could
only create email invitations, and therefore the response would never include
reusable invitation links for these users.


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
    "result": "success",
    "msg": "",
    "invites": [
      {
        "email": "example@zulip.com",
        "expiry_date": null,
        "id": 1,
        "invited": 1710606654,
        "invited_as": 200,
        "invited_by_user_id": 9,
        "notify_referrer_on_join": true,
        "is_multiuse": false
      },
      {
        "expiry_date": 1711463862,
        "id": 1,
        "invited": 1710599862,
        "invited_as": 400,
        "invited_by_user_id": 9,
        "is_multiuse": true,
        "notify_referrer_on_join": true,
        "link_url": "https://example.zulipchat.com/join/yddhtzk4jgl7rsmazc5fyyyy/"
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
  
  - `invites` (optional)
    Type: Array<Invite>
    
    An array of objects, each representing a single unexpired
    [invitation](/help/invite-new-users).
    
    
    Items:
      Reference: [Invite](/api/models/invite.md); Type: Invite
      
      A dictionary containing details about an [invitation](/help/invite-new-users).
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/invites'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/invites', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/invites')
print(response.text)
```
