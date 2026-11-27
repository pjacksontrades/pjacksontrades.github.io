# Regenerate a bot's API key

`POST /bots/{bot_id}/api_key/regenerate`

Generate a new API key for a bot user. Only the bot's owner and
organization administrators have access to a bot's API key.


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

- `bot_id` (path, integer, required) - The user ID of the target bot.

  Type: integer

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
    "msg": "",
    "result": "success",
    "api_key": "hkA04ZYcqXKalvYMA8OeXSfzUOLrtbZv"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `api_key` (optional)
    Type: string
    
    The new API key for the bot.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response when the bot ID is invalid:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "No such bot",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/bots/17/api_key/regenerate'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/bots/17/api_key/regenerate', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/bots/17/api_key/regenerate')
print(response.text)
```
