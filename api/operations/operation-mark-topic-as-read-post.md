# Mark messages in a topic as read

`POST /mark_topic_as_read`

Mark all the unread messages in a topic as read.

**Changes**: Deprecated; clients should use the [update personal message
flags for narrow](/api/update-message-flags-for-narrow) endpoint instead
as this endpoint will be removed in a future release.


Deprecated.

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

- `stream_id` (required)
  Type: integer
  
  The ID of the channel to access.
  
  
  Example:
  
  ```json
  43
  ```

- `topic_name` (required)
  Type: string
  
  The name of the topic whose messages should be marked as read.
  
  Note: When the value of `realm_empty_topic_display_name` found in
  the [POST /register](/api/register-queue) response is used for this
  parameter, it is interpreted as an empty string.
  
  **Changes**: Before Zulip 10.0 (feature level 334), empty string
  was not a valid topic name for channel messages.
  
  
  Example:
  
  ```json
  "new coffee machine"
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

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/mark_topic_as_read' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'stream_id=43&topic_name=new%20coffee%20machine'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/mark_topic_as_read', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'stream_id=43&topic_name=new%20coffee%20machine',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/mark_topic_as_read',
    data='stream_id=43&topic_name=new%20coffee%20machine'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
