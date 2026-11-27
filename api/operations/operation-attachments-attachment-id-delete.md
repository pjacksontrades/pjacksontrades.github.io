# Delete an attachment

`DELETE /attachments/{attachment_id}`

Delete an uploaded file given its attachment ID.

Note that uploaded files that have been referenced in at least
one message are automatically deleted once the last message
containing a link to them is deleted (whether directly or via
a [message retention policy](/help/message-retention-policy)).

Uploaded files that are never used in a message are
automatically deleted a few weeks after being uploaded.

Attachment IDs can be contained from [GET /attachments](/api/get-attachments).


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

- `attachment_id` (path, integer, required) - The ID of the attachment to be deleted.

  Type: integer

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
    
    A typical failed JSON response for when the `attachment_id` is invalid
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Invalid attachment",
      "code": "BAD_REQUEST"
    }
    ```

- 401: Error.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for when the user is not logged in:
  
  
  Example:
  
  ```json
  {
    "code": "UNAUTHORIZED",
    "result": "error",
    "msg": "Not logged in: API authentication or user session required"
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/attachments/1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/attachments/1', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/attachments/1')
print(response.text)
```
