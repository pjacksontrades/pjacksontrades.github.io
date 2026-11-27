# Get a user's subscribed channels

`GET /users/{user_id}/channels`

Gets the list of channels that the target user is subscribed to.

The [channel security model](/help/channel-permissions) means only those
subscribed channels to which the acting user has metadata access are
returned.

For organization administrators, this is guaranteed to be all channels
the target user is subscribed to, since organization administrators
implicitly have metadata access to all channels.

**Changes**: Prior to Zulip 12.0 (feature level 458), target users that
were bots resulted in a permissions error.

New in Zulip 12.0 (feature level 440).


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
    "subscribed_channel_ids": [
      3,
      5,
      10
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `subscribed_channel_ids` (optional)
    Type: Array<integer>
    
    IDs of the channels that the target user is subscribed to
    (limited by the acting user's permissions to view subscribers).
    
    
    Items:
      Type: integer
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/12/channels'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/12/channels', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/12/channels')
print(response.text)
```
