# Create drafts

`POST /drafts`

Create one or more drafts on the server. These drafts will be automatically
synchronized to other clients via `drafts` events.


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Request body: application/x-www-form-urlencoded

Type: object

- `drafts` (optional)
  Type: Array<Draft>
  
  A JSON-encoded list of containing new draft objects.
  
  
  Example:
  
  ```json
  [
    {
      "type": "stream",
      "to": [
        1
      ],
      "topic": "questions",
      "content": "What are the contribution guidelines for this project?",
      "timestamp": 1595479019
    }
  ]
  ```
  
  Items:
    Reference: [Draft](/api/models/draft.md); Type: Draft
    
    A dictionary for representing a message draft.
    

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
    "ids": [
      1,
      2,
      3
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `ids` (optional)
    Type: Array<integer>
    
    An array of the IDs for the drafts that were just created in the same
    order as they were submitted.
    
    
    Items:
      Type: integer
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  JSON response for when a draft targeted towards a channel does not specify
  exactly one channel ID:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Must specify exactly 1 channel ID for channel messages",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/drafts' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'drafts=%5Bobject%20Object%5D'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/drafts', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'drafts=%5Bobject%20Object%5D',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/drafts',
    data='drafts=%5Bobject%20Object%5D'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
