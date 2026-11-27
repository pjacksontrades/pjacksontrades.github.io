# Create a saved snippet

`POST /saved_snippets`

Create a new saved snippet for the current user.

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

Request body: application/x-www-form-urlencoded (required)

Type: object

- `title` (required)
  Type: string
  
  The title of the saved snippet.
  
  
  Example:
  
  ```json
  "Example title"
  ```

- `content` (required)
  Type: string
  
  The content of the saved snippet in [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
  
  Clients should insert this content into a message when using
  a saved snippet.
  
  
  Example:
  
  ```json
  "Welcome to the organization."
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
    "result": "success",
    "msg": "",
    "saved_snippet_id": 1
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `saved_snippet_id` (optional)
    Type: integer
    
    The unique ID of the saved snippet created.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for when either title or content is
  empty:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Title cannot be empty.",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/saved_snippets' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'title=Example%20title&content=Welcome%20to%20the%20organization.'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/saved_snippets', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'title=Example%20title&content=Welcome%20to%20the%20organization.',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/saved_snippets',
    data='title=Example%20title&content=Welcome%20to%20the%20organization.'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
