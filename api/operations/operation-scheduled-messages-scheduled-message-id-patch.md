# Edit a scheduled message

`PATCH /scheduled_messages/{scheduled_message_id}`

Edit an existing [scheduled message](/help/schedule-a-message).

**Changes**: New in Zulip 7.0 (feature level 184).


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

- `scheduled_message_id` (path, integer, required) - The ID of the scheduled message to update.

This is different from the unique ID that the message would have
after being sent.

  Type: integer

Request body: application/x-www-form-urlencoded

Type: object

- `type` (optional)
  Type: string
  
  The type of scheduled message to be sent. `"direct"` for a direct
  message and `"stream"` or `"channel"` for a channel message.
  
  When updating the type of the scheduled message, the `to` parameter
  is required. And, if updating the type of the scheduled message to
  `"stream"`/`"channel"`, then the `topic` parameter is also required.
  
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
  "stream"
  ```

- `to` (optional)
  Type: integer | Array<integer>
  
  The scheduled message's tentative target audience.
  
  For channel messages, the integer ID of the channel.
  For direct messages, a list containing integer user IDs.
  
  Required when updating the `type` of the scheduled message.
  
  
  Example:
  
  ```json
  11
  ```
  
  oneOf:
    Type: integer
  
    Type: Array<integer>
    
    minLength: 1
    
    Items:
      Type: integer

- `content` (optional)
  Type: string
  
  The updated content of the scheduled message.
  
  Clients should use the `max_message_length` returned by the
  [`POST /register`](/api/register-queue) endpoint to determine
  the maximum message size.
  
  
  Example:
  
  ```json
  "Hello"
  ```

- `topic` (optional)
  Type: string
  
  The updated topic of the scheduled message.
  
  Required when updating the `type` of the scheduled message to
  `"stream"` or `"channel"`. Ignored when the existing or updated
  `type` of the scheduled message is `"direct"` (or `"private"`).
  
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

- `scheduled_delivery_timestamp` (optional)
  Type: integer
  
  The UNIX timestamp for when the message will be sent,
  in UTC seconds.
  
  Required when updating a scheduled message that the server
  has already tried and failed to send. This state is indicated
  with `"failed": true` in `scheduled_messages` objects; see
  response description at
  [`GET /scheduled_messages`](/api/get-scheduled-messages#response).
  
  
  Example:
  
  ```json
  3165826990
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
    "result": "success",
    "msg": ""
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

- 404: Not Found.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for when no scheduled message exists
  with the provided ID:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "result": "error",
    "msg": "Scheduled message does not exist"
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/scheduled_messages/2' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'type=stream&to=11&content=Hello&topic=Castle&scheduled_delivery_timestamp=3165826990'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/scheduled_messages/2', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'type=stream&to=11&content=Hello&topic=Castle&scheduled_delivery_timestamp=3165826990',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/scheduled_messages/2',
    data='type=stream&to=11&content=Hello&topic=Castle&scheduled_delivery_timestamp=3165826990'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
