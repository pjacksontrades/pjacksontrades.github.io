# Update user group members

`POST /user_groups/{user_group_id}/members`

Update the members of a [user group](/help/user-groups). The
user IDs must correspond to non-deactivated users.

**Changes**: Prior to Zulip 12.0 (feature level 496), bot
users were not permitted to call this endpoint.

Prior to Zulip 11.0 (feature level 391), members
could not be added or removed from a deactivated group.

**Changes**: Prior to Zulip 10.0 (feature level 303), group memberships of
deactivated users were visible to the API and could be edited via this endpoint.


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

Request body: application/x-www-form-urlencoded

Type: object

- `delete` (optional)
  Type: Array<integer>
  
  The list of user IDs to be removed from the user group.
  
  
  Example:
  
  ```json
  [
    10
  ]
  ```
  
  Items:
    Type: integer

- `add` (optional)
  Type: Array<integer>
  
  The list of user IDs to be added to the user group.
  
  
  Example:
  
  ```json
  [
    12,
    13
  ]
  ```
  
  Items:
    Type: integer

- `delete_subgroups` (optional)
  Type: Array<integer>
  
  The list of user group IDs to be removed from the user group.
  
  **Changes**: New in Zulip 10.0 (feature level 311).
  
  
  Example:
  
  ```json
  [
    9
  ]
  ```
  
  Items:
    Type: integer

- `add_subgroups` (optional)
  Type: Array<integer>
  
  The list of user group IDs to be added to the user group.
  
  **Changes**: New in Zulip 10.0 (feature level 311).
  
  
  Example:
  
  ```json
  [
    9
  ]
  ```
  
  Items:
    Type: integer

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [JsonSuccess](/api/models/jsonsuccess.md)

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
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/user_groups/38/members' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'delete=10&add=12&add=13&delete_subgroups=9&add_subgroups=9'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups/38/members', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'delete=10&add=12&add=13&delete_subgroups=9&add_subgroups=9',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/user_groups/38/members',
    data='delete=10&add=12&add=13&delete_subgroups=9&add_subgroups=9'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
