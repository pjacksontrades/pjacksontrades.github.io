# Get a bot's stored data

`GET /bot_storage`

!!! warn ""

    **Note:** This endpoint is only available to [bot user](/help/bots-overview)
    accounts.

Retrieve [data stored](/help/interactive-bots-api#bot_handlerstorage)
for a bot user.

**Changes**: Prior to Zulip 12.0 (feature level 494), users who
were not bots could access this endpoint.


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

- `keys` (query, unknown, optional) - A JSON-encoded list of keys for data in the bot's storage.

If not provided, then all data that's stored for the bot is
returned.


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
    "storage": {
      "foo": "bar"
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `storage` (optional)
    Type: object
    
    A dictionary with string key-value pairs of
    data stored for the bot user.
    
    If the `keys` parameter was passed, then only
    the key-value pairs matching the list of keys
    will be returned.
    
    
    Additional properties: 
      Type: string
      
      `{key}`: The stored string value for this key.
      
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response when a requested key does not exist
    in the bot's storage:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Key does not exist.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response when the user is not a bot:
    
    
    Example:
    
    ```json
    {
      "code": "PERMISSION_DENIED",
      "msg": "Must be a bot user",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/bot_storage'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/bot_storage', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/bot_storage')
print(response.text)
```
