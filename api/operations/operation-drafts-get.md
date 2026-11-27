# Get drafts

`GET /drafts`

Fetch all drafts for the current user.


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
    "count": 3,
    "drafts": [
      {
        "id": 1,
        "type": "stream",
        "to": [
          3
        ],
        "topic": "sync drafts",
        "content": "Let's add backend support for syncing drafts.",
        "timestamp": 1595479019
      },
      {
        "id": 2,
        "type": "private",
        "to": [
          4
        ],
        "topic": "",
        "content": "What if we made it possible to sync drafts in Zulip?",
        "timestamp": 1595479019
      },
      {
        "id": 3,
        "type": "private",
        "to": [
          4,
          10
        ],
        "topic": "",
        "content": "What if we made it possible to sync drafts in Zulip?",
        "timestamp": 1595479019
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `count` (optional)
    Type: integer
    
    The number of drafts the user currently has. Also the
    number of drafts returned under "drafts".
    
    
    Example:
    
    ```json
    3
    ```
  
  - `drafts` (optional)
    Type: Array<Draft>
    
    Returns all of the current user's drafts, in order of last edit time
    (with the most recently edited draft appearing first).
    
    
    Items:
      Reference: [Draft](/api/models/draft.md); Type: Draft
      
      A dictionary for representing a message draft.
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/drafts'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/drafts', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/drafts')
print(response.text)
```
