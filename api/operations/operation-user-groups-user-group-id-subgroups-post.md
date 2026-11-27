# Update subgroups of a user group

`POST /user_groups/{user_group_id}/subgroups`

Update the subgroups of a [user group](/help/user-groups).

**Changes**: Prior to Zulip 12.0 (feature level 496), bot
users were not permitted to call this endpoint.

Prior to Zulip 11.0 (feature level 391), subgroups
could not be added or removed from a deactivated group.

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

Request body: application/x-www-form-urlencoded

Type: object

- `delete` (optional)
  Type: Array<integer>
  
  The list of user group IDs to be removed from the user group.
  
  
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
  
  The list of user group IDs to be added to the user group.
  
  
  Example:
  
  ```json
  [
    10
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
curl -X POST 'https://example.zulipchat.com/api/v1/user_groups/38/subgroups' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'delete=10&add=10'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups/38/subgroups', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'delete=10&add=10',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/user_groups/38/subgroups',
    data='delete=10&add=10'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
