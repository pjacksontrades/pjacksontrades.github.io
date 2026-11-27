# Deactivate a user group

`POST /user_groups/{user_group_id}/deactivate`

Deactivate a user group. Deactivated user groups cannot be
used for mentions, permissions, or any other purpose, but can
be reactivated or renamed.

Deactivating user groups is preferable to deleting them from
the database, since the deactivation model allows audit logs
of changes to sensitive group-valued permissions to be
maintained.

**Changes**: New in Zulip 10.0 (feature level 290).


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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response when the user group ID is invalid.
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Invalid user group",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response when the user group being deactivated
    is used for a setting or as a subgroup.
    
    **Changes**: New in Zulip 10.0 (feature level 298). Previously,
    this error returned the `"BAD_REQUEST"` code.
    
    
    Example:
    
    ```json
    {
      "code": "CANNOT_DEACTIVATE_GROUP_IN_USE",
      "msg": "Cannot deactivate user group in use.",
      "objections": [
        {
          "type": "realm",
          "settings": [
            "can_create_public_channel_group"
          ]
        }
      ],
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/user_groups/38/deactivate'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups/38/deactivate', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/user_groups/38/deactivate')
print(response.text)
```
