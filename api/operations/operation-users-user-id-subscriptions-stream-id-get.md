# Get subscription status

`GET /users/{user_id}/subscriptions/{stream_id}`

Check whether a user is subscribed to a channel.

**Changes**: Prior to Zulip 12.0 (feature level 458), this endpoint
did not support querying subscriptions of bot users.

New in Zulip 3.0 (feature level 12).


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

- `stream_id` (path, integer, required) - The ID of the channel to access.

  Type: integer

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
    "is_subscribed": false
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `is_subscribed` (optional)
    Type: boolean
    
    Whether the user is subscribed to the channel.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/12/subscriptions/1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/12/subscriptions/1', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/12/subscriptions/1')
print(response.text)
```
