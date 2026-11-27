# Get all custom emoji

`GET /realm/emoji`

Get all the custom emoji in the user's organization.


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
    "emoji": {
      "1": {
        "id": "1",
        "name": "green_tick",
        "source_url": "/user_avatars/1/emoji/images/1.png",
        "deactivated": false,
        "author_id": 5
      }
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `emoji` (optional)
    Type: object
    
    An object in which keys are RealmEmoji ids, and the
    values describe the custom emoji for that id.
    
    
    Additional properties: 
      Reference: [RealmEmoji](/api/models/realmemoji.md); Type: RealmEmoji
      
      Object containing details about an emoji. It has the
      following properties:
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/realm/emoji'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/emoji', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/realm/emoji')
print(response.text)
```
