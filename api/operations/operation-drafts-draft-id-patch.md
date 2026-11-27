# Edit a draft

`PATCH /drafts/{draft_id}`

Edit a draft on the server. The edit will be automatically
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

Parameters:

- `draft_id` (path, integer, required) - The ID of the draft to be edited.

  Type: integer

Request body: application/x-www-form-urlencoded (required)

Type: object

- `draft` (required)
  Type: Draft & any
  
  allOf:
    Reference: [Draft](/api/models/draft.md); Type: Draft
    
    A dictionary for representing a message draft.
    
  
    Type: any
    
    A JSON-encoded object containing a replacement draft object for this ID.
    
    
    Example:
    
    ```json
    {
      "type": "stream",
      "to": [
        1
      ],
      "topic": "questions",
      "content": "how tough is a Lamy Safari?",
      "timestamp": 1595479019
    }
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
  
  A typical failed JSON response for when no draft exists with
  the provided ID:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "result": "error",
    "msg": "Draft does not exist"
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/drafts/2' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'type=stream&to=1&topic=questions&content=how%20tough%20is%20a%20Lamy%20Safari%3F&timestamp=1595479019'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/drafts/2', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'type=stream&to=1&topic=questions&content=how%20tough%20is%20a%20Lamy%20Safari%3F&timestamp=1595479019',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/drafts/2',
    data='type=stream&to=1&topic=questions&content=how%20tough%20is%20a%20Lamy%20Safari%3F&timestamp=1595479019'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
