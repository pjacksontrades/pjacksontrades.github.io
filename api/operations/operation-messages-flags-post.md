# Update personal message flags

`POST /messages/flags`

Add or remove personal message flags like `read` and `starred`
on a collection of message IDs.

See also the endpoint for [updating flags on a range of
messages within a narrow](/api/update-message-flags-for-narrow).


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

- `messages` (required)
  Type: Array<integer>
  
  An array containing the IDs of the target messages.
  
  
  Example:
  
  ```json
  [
    4,
    8,
    15
  ]
  ```
  
  Items:
    Type: integer

- `op` (required)
  Type: string
  
  Whether to `add` the flag or `remove` it.
  
  
  enum: ["add","remove"]
  
  Example:
  
  ```json
  "add"
  ```

- `flag` (required)
  Type: string
  
  The flag that should be added/removed.
  
  
  Example:
  
  ```json
  "read"
  ```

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
    "messages": [
      4,
      18,
      15
    ],
    "ignored_because_not_subscribed_channels": [
      12,
      13,
      9
    ],
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `messages` (optional)
    Type: Array<integer>
    
    An array with the IDs of the modified messages.
    
    
    Items:
      Type: integer
  
  - `ignored_because_not_subscribed_channels` (optional)
    Type: Array<integer>
    
    Only present if the flag is `read` and the operation is `remove`.
    
    Zulip has an invariant that all unread messages must be in channels
    the user is subscribed to. This field will contain a list of the
    channels whose messages were skipped to mark as unread because the
    user is not subscribed to them.
    
    **Changes**: New in Zulip 10.0 (feature level 355).
    
    
    Items:
      Type: integer
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/messages/flags' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'messages=4&messages=8&messages=15&op=add&flag=read'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/flags', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'messages=4&messages=8&messages=15&op=add&flag=read',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/messages/flags',
    data='messages=4&messages=8&messages=15&op=add&flag=read'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
