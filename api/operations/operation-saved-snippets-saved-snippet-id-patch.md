# Edit a saved snippet

`PATCH /saved_snippets/{saved_snippet_id}`

Edit a saved snippet for the current user.

**Changes**: New in Zulip 10.0 (feature level 368).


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

- `saved_snippet_id` (path, integer, required) - The ID of the saved snippet to edit.

  Type: integer

Request body: application/x-www-form-urlencoded

Type: object

- `title` (optional)
  Type: string
  
  The title of the saved snippet.
  
  
  Example:
  
  ```json
  "Welcome message"
  ```

- `content` (optional)
  Type: string
  
  The content of the saved snippet in the original [Zulip-flavored Markdown](/help/format-your-message-using-markdown) format.
  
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
  
  A typical failed JSON response for when no saved snippet exists
  with the provided ID:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "result": "error",
    "msg": "Saved snippet does not exist."
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/saved_snippets/3' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'title=Welcome%20message&content=Welcome%20to%20the%20organization.'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/saved_snippets/3', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'title=Welcome%20message&content=Welcome%20to%20the%20organization.',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/saved_snippets/3',
    data='title=Welcome%20message&content=Welcome%20to%20the%20organization.'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
