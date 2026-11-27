# Update a bot's stored data

`PUT /bot_storage`

!!! warn ""

    **Note:** This endpoint is only available to [bot user](/help/bots-overview)
    accounts.

Add or update [data stored](/help/interactive-bots-api#bot_handlerstorage)
for a bot user.

Each bot has a limited storage set by the server, which normally is a
default of 10,000,000 characters.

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

Request body: application/x-www-form-urlencoded (required)

Type: object

- `storage` (required)
  Type: object
  
  A JSON-encoded dictionary mapping string keys to string values
  that will be added to the bot's storage.
  
  If the bot's storage already has a specific key, then the value
  stored for that key will be updated for the new value.
  
  
  Example:
  
  ```json
  {
    "foo": "bar"
  }
  ```
  
  Additional properties: 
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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response when the request would exceed the
    server's storage size limit:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Request exceeds storage limit by 42 characters. The limit is 10000000 characters.",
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
curl -X PUT 'https://example.zulipchat.com/api/v1/bot_storage' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'foo=bar'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/bot_storage', {
  method: 'PUT',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'foo=bar',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.put(
    'https://example.zulipchat.com/api/v1/bot_storage',
    data='foo=bar'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
