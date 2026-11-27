# Update personal preferences for a topic

`POST /user_topics`

This endpoint is used to update the personal preferences for a topic,
such as the topic's visibility policy, which is used to implement
[mute a topic](/help/mute-a-topic) and related features.

This endpoint can be used to update the visibility policy for the single
channel and topic pair indicated by the parameters for a user.

**Changes**: New in Zulip 7.0 (feature level 170). Previously,
toggling whether a topic was muted or unmuted was managed by the
[PATCH /users/me/subscriptions/muted_topics](/api/mute-topic) endpoint.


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
  1
  ```

- `topic` (required)
  Type: string
  
  The topic for which the personal preferences needs to be updated.
  Note that the request will succeed regardless of whether
  any messages have been sent to the specified topic.
  
  Clients should use the `max_topic_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum topic length.
  
  Note: When the value of `realm_empty_topic_display_name` found in
  the [POST /register](/api/register-queue) response is used for this
  parameter, it is interpreted as an empty string.
  
  **Changes**: Before Zulip 10.0 (feature level 334), empty string
  was not a valid topic name for channel messages.
  
  
  Example:
  
  ```json
  "dinner"
  ```

- `visibility_policy` (required)
  Type: integer
  
  Controls which visibility policy to set.
  
  - 0 = None. Removes the visibility policy previously set for the topic.
  - 1 = Muted. [Mutes the topic](/help/mute-a-topic) in a channel.
  - 2 = Unmuted. [Unmutes the topic](/help/mute-a-topic) in a muted channel.
  - 3 = Followed. [Follows the topic](/help/follow-a-topic).
  
  In an unmuted channel, a topic visibility policy of unmuted will have the
  same effect as the "None" visibility policy.
  
  **Changes**: In Zulip 7.0 (feature level 219), added followed as
  a visibility policy option.
  
  
  enum: [0,1,2,3]
  
  Example:
  
  ```json
  1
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
curl -X POST 'https://example.zulipchat.com/api/v1/user_topics' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'stream_id=1&topic=dinner&visibility_policy=1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_topics', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'stream_id=1&topic=dinner&visibility_policy=1',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/user_topics',
    data='stream_id=1&topic=dinner&visibility_policy=1'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
