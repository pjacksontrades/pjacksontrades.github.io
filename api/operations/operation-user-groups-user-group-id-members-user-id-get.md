# Get user group membership status

`GET /user_groups/{user_group_id}/members/{user_id}`

Check whether a user is member of user group.

**Changes**: Prior to Zulip 12.0 (feature level 496), bot
users were not permitted to call this endpoint.

Prior to Zulip 12.0 (feature level 458), this endpoint
did not support querying group membership of bot users.

Prior to Zulip 10.0 (feature level 303),
this would return true when passed a deactivated user
who was a member of the user group before being deactivated.

New in Zulip 6.0 (feature level 127).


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

- `user_group_id` (path, integer, required) - The ID of the target user group.

  Type: integer

- `user_id` (path, integer, required) - The target user's ID.

  Type: integer

- `direct_member_only` (query, boolean, optional) - Whether to consider only the direct members of user group and not members
of its subgroups. Default is `false`.

  Type: boolean

Responses:

- 200: Success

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
    "is_user_group_member": false
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `is_user_group_member` (optional)
    Type: boolean
    
    Whether the user is member of user group.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/user_groups/38/members/12?direct_member_only=false'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups/38/members/12?direct_member_only=false', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/user_groups/38/members/12?direct_member_only=false')
print(response.text)
```
