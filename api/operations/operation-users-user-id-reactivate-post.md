# Reactivate a user

`POST /users/{user_id}/reactivate`

[Reactivates a
user](https://zulip.com/help/deactivate-or-reactivate-a-user)
given their user ID.

If the user is a bot whose owner is deactivated, the acting user
becomes the bot's owner, and the bot's API key is regenerated.

**Changes**: Starting with Zulip 13.0 (feature level 516),
the bot's API key is regenerated when reactivating a bot changes
its owner. This change was also backported to the Zulip 12.x
series, at feature level 501.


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

- `user_id` (path, integer, required) - The target user's ID.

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
curl -X POST 'https://example.zulipchat.com/api/v1/users/12/reactivate'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/12/reactivate', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/users/12/reactivate')
print(response.text)
```
