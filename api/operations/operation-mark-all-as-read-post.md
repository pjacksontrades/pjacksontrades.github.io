# Mark all messages as read

`POST /mark_all_as_read`

Marks all of the current user's unread messages as read.

Because this endpoint marks messages as read in batches, it is possible
for the request to time out after only marking some messages as read.
When this happens, the `complete` boolean field in the success response
will be `false`. Clients should repeat the request when handling such a
response. If all messages were marked as read, then the success response
will return `"complete": true`.

**Changes**: Deprecated; clients should use the [update personal message
flags for narrow](/api/update-message-flags-for-narrow) endpoint instead
as this endpoint will be removed in a future release.

Before Zulip 8.0 (feature level 211), if the server's
processing was interrupted by a timeout, but some messages were marked
as read, then it would return `"result": "partially_completed"`, along
with a `code` field for an error string, in the success response to
indicate that there was a timeout and that the client should repeat the
request.

Before Zulip 6.0 (feature level 153), this request did a single atomic
operation, which could time out with 10,000s of unread messages to mark
as read. As of this feature level, messages are marked as read in
batches, starting with the newest messages, so that progress is made
even if the request times out. And, instead of returning an error when
the request times out and some messages have been marked as read, a
success response with `"result": "partially_completed"` is returned.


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
    "msg": "",
    "result": "success",
    "complete": true
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `complete` (required)
    Type: boolean
    
    Whether all unread messages were marked as read.
    
    Will be `false` if the request successfully marked
    some, but not all, messages as read.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/mark_all_as_read'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/mark_all_as_read', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/mark_all_as_read')
print(response.text)
```
