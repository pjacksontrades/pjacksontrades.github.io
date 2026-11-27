# Get attachments

`GET /attachments`

Fetch metadata on files uploaded by the requesting user.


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
    "attachments": [
      {
        "id": 1,
        "name": "166050.jpg",
        "path_id": "2/ce/DfOkzwdg_IwlrN3myw3KGtiJ/166050.jpg",
        "size": 571946,
        "create_time": 1588145417,
        "message_ids": [
          102,
          103
        ]
      }
    ],
    "upload_space_used": 571946
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `attachments` (optional)
    Type: Array<Attachment>
    
    A list of `attachment` objects, each containing
    details about a file uploaded by the user.
    
    
    Items:
      Reference: [Attachment](/api/models/attachment.md); Type: Attachment
      
      Dictionary containing details of a file uploaded by a user.
      
  
  - `upload_space_used` (optional)
    Type: integer
    
    The total size of all files uploaded by users in the organization,
    in bytes.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/attachments'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/attachments', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/attachments')
print(response.text)
```
