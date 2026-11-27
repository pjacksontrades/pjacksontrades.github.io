# Get topics in a channel

`GET /users/me/{stream_id}/topics`

Get all topics the user has access to in a specific channel.

Note that for [private channels with
protected history](/help/channel-permissions#private-channels),
the user will only have access to topics of messages sent after they
[subscribed to](/api/subscribe) the channel. Similarly, a user's
[bot](/help/bots-overview#bot-type) will only have access to messages
sent after the bot was subscribed to the channel, instead of when the
user subscribed.

**Changes**: Before Zulip 12.0 (feature level 480), this
endpoint was not supported for archived channels.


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

- `allow_empty_topic_name` (query, boolean, optional) - Whether the client supports processing the empty string as
a topic name in the returned data.

If `false`, the value of `realm_empty_topic_display_name`
found in the [`POST /register`](/api/register-queue) response is
returned replacing the empty string as the topic name.

**Changes**: New in Zulip 10.0 (feature level 334). Previously,
the empty string was not a valid topic.

  Type: boolean
  
  default: false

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
    "topics": [
      {
        "max_id": 26,
        "name": "Denmark3"
      },
      {
        "max_id": 23,
        "name": "Denmark1"
      },
      {
        "max_id": 6,
        "name": "Denmark2"
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `topics` (optional)
    Type: Array<object>
    
    An array of objects with information about user-accessible
    topics in the specified channel, sorted by recency (i.e.,
    the topic with the most recent message is ordered first).
    
    
    Items:
      Type: object
      
      - `max_id` (optional)
        Type: integer
        
        The message ID of the last message sent to this topic.
        
      
      - `name` (optional)
        Type: string
        
        The name of the topic.
        
      
      Additional properties: false
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidChannelError](/api/models/invalidchannelerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the user is attempting to fetch the topics
  of a non-existing channel (or also a private channel they don't have access to):
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/me/1/topics?allow_empty_topic_name=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/1/topics?allow_empty_topic_name=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/me/1/topics?allow_empty_topic_name=true')
print(response.text)
```
