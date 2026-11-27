# Deactivate custom emoji

`DELETE /realm/emoji/{emoji_name}`

[Deactivate a custom emoji](/help/custom-emoji#deactivate-custom-emoji) from
the user's organization.

Users can only deactivate custom emoji that they added themselves except for
organization administrators, who can deactivate any custom emoji.

Note that deactivated emoji will still be visible in old messages, reactions,
user statuses and channel descriptions.

**Changes**: Before Zulip 8.0 (feature level 190), this endpoint returned an
HTTP status code of 400 when the emoji did not exist, instead of 404.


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

- `emoji_name` (path, string, required) - The name of the custom emoji to deactivate.

  Type: string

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

- 404: Not Found.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when no emoji exists with the provided name:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "result": "error",
    "msg": "Emoji 'green_tick' does not exist"
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/realm/emoji/green_tick'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/emoji/green_tick', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/realm/emoji/green_tick')
print(response.text)
```
