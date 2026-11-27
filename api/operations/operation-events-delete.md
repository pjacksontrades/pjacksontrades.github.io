# Delete an event queue

`DELETE /events`

Delete a previously registered queue.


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

- `queue_id` (required)
  Type: string
  
  The ID of an event queue that was previously registered via
  `POST /api/v1/register` (see [Register a queue](/api/register-queue)).
  
  
  Example:
  
  ```json
  "fb67bf8a-c031-47cc-84cf-ed80accacda8"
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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [BadEventQueueIdError](/api/models/badeventqueueiderror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical JSON response for when the `queue_id` is non-existent or the
  associated queue has already been deleted:
  

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/events' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/events', {
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete(
    'https://example.zulipchat.com/api/v1/events',
    data='queue_id=fb67bf8a-c031-47cc-84cf-ed80accacda8'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
