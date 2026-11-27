# Get subgroups of a user group

`GET /user_groups/{user_group_id}/subgroups`

Get the subgroups of a [user group](/help/user-groups).

**Changes**: Prior to Zulip 12.0 (feature level 496), bot
users were not permitted to call this endpoint.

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

- `direct_subgroup_only` (query, boolean, optional) - Whether to consider only direct subgroups of the user group
or subgroups of subgroups also.

  Type: boolean
  
  default: false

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
    "subgroups": [
      2,
      3
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `subgroups` (optional)
    Type: Array<integer>
    
    A list containing the IDs of subgroups of the user group.
    
    
    Items:
      Type: integer
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/user_groups/38/subgroups?direct_subgroup_only=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups/38/subgroups?direct_subgroup_only=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/user_groups/38/subgroups?direct_subgroup_only=true')
print(response.text)
```
