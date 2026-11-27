# Get all saved snippets

`GET /saved_snippets`

Fetch all the saved snippets for the current user.

**Changes**: New in Zulip 10.0 (feature level 297).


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
    "saved_snippets": [
      {
        "id": 1,
        "title": "Example",
        "content": "Welcome to the organization.",
        "date_created": 1681662420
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
  
  - `saved_snippets` (optional)
    Type: Array<SavedSnippet>
    
    An array of dictionaries containing data on all of the current user's
    saved snippets.
    
    
    Items:
      Reference: [SavedSnippet](/api/models/savedsnippet.md); Type: SavedSnippet
      
      Object containing the details of the saved snippet.
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/saved_snippets'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/saved_snippets', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/saved_snippets')
print(response.text)
```
