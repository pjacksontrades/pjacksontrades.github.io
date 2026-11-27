# Create a scheduled message

`POST /scheduled_messages`

Create a new [scheduled message](/help/schedule-a-message).

**Changes**: In Zulip 7.0 (feature level 184), moved support for
[editing a scheduled message](/api/update-scheduled-message) to a
separate API endpoint, which removed the `scheduled_message_id`
parameter from this endpoint.

New in Zulip 7.0 (feature level 179).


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

- `type` (required)
  Type: string
  
  The type of scheduled message to be sent. `"direct"` for a direct
  message and `"stream"` or `"channel"` for a channel message.
  
  Note that, while `"private"` is supported for scheduling direct
  messages, clients are encouraged to use to the modern convention of
  `"direct"` to indicate this message type, because support for
  `"private"` may eventually be removed.
  
  **Changes**: In Zulip 9.0 (feature level 248), `"channel"` was added as
  an additional value for this parameter to indicate the type of a channel
  message.
  
  
  enum: ["direct","channel","stream","private"]
  
  Example:
  
  ```json
  "direct"
  ```

- `to` (required)
  Type: integer | Array<integer>
  
  The scheduled message's tentative target audience.
  
  For channel messages, the integer ID of the channel.
  For direct messages, a list containing integer user IDs.
  
  
  Example:
  
  ```json
  [
    9,
    10
  ]
  ```
  
  oneOf:
    Type: integer
  
    Type: Array<integer>
    
    minLength: 1
    
    Items:
      Type: integer

- `content` (required)
  Reference: [RequiredContent](/api/models/requiredcontent.md); Type: RequiredContent
  
  The content of the message.
  
  Clients should use the `max_message_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum message size.
  
  
  Example:
  
  ```json
  "Hello"
  ```

- `topic` (optional)
  Type: string
  
  The topic of the message. Only required for channel messages
  (`"type": "stream"` or `"type": "channel"`), ignored otherwise.
  
  Clients should use the `max_topic_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum topic length.
  
  Note: When `"(no topic)"` or the value of `realm_empty_topic_display_name`
  found in the [POST /register](/api/register-queue) response is used for this
  parameter, it is interpreted as an empty string.
  
  When [topics are required](/help/require-topics), this parameter can't
  be `"(no topic)"`, an empty string, or the value of `realm_empty_topic_display_name`.
  
  **Changes**: Before Zulip 10.0 (feature level 370), `"(no topic)"`
  was not interpreted as an empty string.
  
  Before Zulip 10.0 (feature level 334), empty string
  was not a valid topic name for channel messages.
  
  
  Example:
  
  ```json
  "Castle"
  ```

- `scheduled_delivery_timestamp` (required)
  Type: integer
  
  The UNIX timestamp for when the message will be sent,
  in UTC seconds.
  
  
  Example:
  
  ```json
  3165826990
  ```

- `read_by_sender` (optional)
  Type: boolean
  
  Whether the message should be initially marked read by its
  sender. If unspecified, the server uses a heuristic based
  on the client name and the recipient.
  
  **Changes**: New in Zulip 8.0 (feature level 236).
  
  
  Example:
  
  ```json
  true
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
    "scheduled_message_id": 42,
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `scheduled_message_id` (optional)
    Type: integer
    
    The unique ID of the scheduled message.
    
    This is different from the unique ID that the message will have
    after it is sent.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [NonExistingChannelIdError](/api/models/nonexistingchanneliderror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when a channel message is scheduled
    to be sent to a channel that does not exist:
    

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when a direct message is scheduled
    to be sent to a user that does not exist:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Invalid user ID 10",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/scheduled_messages' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'type=direct&to=9&to=10&content=Hello&topic=Castle&scheduled_delivery_timestamp=3165826990&read_by_sender=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/scheduled_messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'type=direct&to=9&to=10&content=Hello&topic=Castle&scheduled_delivery_timestamp=3165826990&read_by_sender=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/scheduled_messages',
    data='type=direct&to=9&to=10&content=Hello&topic=Castle&scheduled_delivery_timestamp=3165826990&read_by_sender=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
