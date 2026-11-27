# Topic muting

`PATCH /users/me/subscriptions/muted_topics`

[Mute or unmute a topic](/help/mute-a-topic) within a channel that
the current user is subscribed to.

**Changes**: Deprecated in Zulip 7.0 (feature level 170). Clients connecting
to newer servers should use the [POST /user_topics](/api/update-user-topic)
endpoint, as this endpoint may be removed in a future release.

Before Zulip 7.0 (feature level 169), this endpoint
returned an error if asked to mute a topic that was already muted
or asked to unmute a topic that had not previously been muted.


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

- `stream_id` (optional)
  Type: integer
  
  The ID of the channel to access.
  
  Clients must provide either `stream` or `stream_id` as a parameter
  to this endpoint, but not both.
  
  **Changes**: New in Zulip 2.0.0.
  
  
  Example:
  
  ```json
  43
  ```

- `stream` (optional)
  Type: string
  
  The name of the channel to access.
  
  Clients must provide either `stream` or `stream_id` as a parameter
  to this endpoint, but not both. Clients should use `stream_id`
  instead of the `stream` parameter when possible.
  
  
  Example:
  
  ```json
  "Denmark"
  ```

- `topic` (required)
  Type: string
  
  The topic to (un)mute. Note that the request will succeed regardless of
  whether any messages have been sent to the specified topic.
  
  Clients should use the `max_topic_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum topic length.
  
  
  Example:
  
  ```json
  "dinner"
  ```

- `op` (required)
  Type: string
  
  Whether to mute (`add`) or unmute (`remove`) the provided topic.
  
  
  enum: ["add","remove"]
  
  Example:
  
  ```json
  "add"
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
curl -X PATCH 'https://example.zulipchat.com/api/v1/users/me/subscriptions/muted_topics' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'stream_id=43&stream=Denmark&topic=dinner&op=add'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/subscriptions/muted_topics', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'stream_id=43&stream=Denmark&topic=dinner&op=add',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/users/me/subscriptions/muted_topics',
    data='stream_id=43&stream=Denmark&topic=dinner&op=add'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
