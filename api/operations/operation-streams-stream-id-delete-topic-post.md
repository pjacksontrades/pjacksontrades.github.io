# Delete a topic

`POST /streams/{stream_id}/delete_topic`

Delete all messages in a topic.

Topics are a field on messages (not an independent data structure), so
deleting all the messages in the topic deletes the topic from Zulip.

Because this endpoint deletes messages in batches, it is possible for
the request to time out after only deleting some messages in the topic.
When this happens, the `complete` boolean field in the success response
will be `false`. Clients should repeat the request when handling such a
response. If all messages in the topic were deleted, then the success
response will return `"complete": true`.

**Changes**: Before Zulip 9.0 (feature level 256), the server never sent
[`stream` op: `update`](/api/get-events#stream-update) events with an
updated `first_message_id` for a channel when the oldest message that
had been sent to it changed.

Before Zulip 8.0 (feature level 211), if the server's
processing was interrupted by a timeout, but some messages in the topic
were deleted, then it would return `"result": "partially_completed"`,
along with a `code` field for an error string, in the success response
to indicate that there was a timeout and that the client should repeat
the request.

As of Zulip 6.0 (feature level 154), instead of returning an error
response when a request times out after successfully deleting some of
the messages in the topic, a success response is returned with
`"result": "partially_completed"` to indicate that some messages were
deleted.

Before Zulip 6.0 (feature level 147), this request did a single atomic
operation, which could time out for very large topics. As of this
feature level, messages are deleted in batches, starting with the newest
messages, so that progress is made even if the request times out and
returns an error.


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

- `stream_id` (path, integer, required) - The ID of the channel to access.

  Type: integer

Request body: application/x-www-form-urlencoded (required)

Type: object

- `topic_name` (required)
  Type: string
  
  The name of the topic to delete.
  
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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  Error when the user does not have permission
  to delete topics in this organization:
  
  
  Example:
  
  ```json
  {
    "result": "error",
    "msg": "Must be an organization administrator",
    "code": "UNAUTHORIZED_PRINCIPAL"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/streams/1/delete_topic' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'topic_name=new%20coffee%20machine'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/streams/1/delete_topic', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'topic_name=new%20coffee%20machine',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/streams/1/delete_topic',
    data='topic_name=new%20coffee%20machine'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
