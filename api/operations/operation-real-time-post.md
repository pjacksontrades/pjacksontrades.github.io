# POST /real-time

(Ignored)


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Request body: application/x-www-form-urlencoded

Type: object

- `event_types` (optional)
  Reference: [Event_types](/api/models/event-types.md); Type: Array<string>
  
  A JSON-encoded array indicating which types of events you're interested
  in. Values that you might find useful include:
  
  - **message** (messages)
  - **subscription** (changes in your subscriptions)
  - **realm_user** (changes to users in the organization and
    their properties, such as their name).
  
  If you do not specify this parameter, you will receive all
  events, and have to filter out the events not relevant to
  your client in your client code. For most applications, one
  is only interested in messages, so one specifies:
  `"event_types": ["message"]`
  
  Event types not supported by the server are ignored, in order to simplify
  the implementation of client apps that support multiple server versions.
  
  
  Example:
  
  ```json
  [
    "message"
  ]
  ```

- `narrow` (optional)
  Reference: [Narrow](/api/models/narrow.md); Type: Array<Array<string>>
  
  A JSON-encoded array of arrays of length 2 indicating the
  [narrow filter(s)](/api/construct-narrow) for which you'd
  like to receive events for.
  
  For example, to receive events for direct messages (including
  group direct messages) received by the user, one can use
  `"narrow": [["is", "dm"]]`.
  
  Unlike the API for [fetching messages](/api/get-messages),
  this narrow parameter is simply a filter on messages that the
  user receives through their channel subscriptions (or because
  they are a recipient of a direct message).
  
  This means that a client that requests a `narrow` filter of
  `[["channel", "Denmark"]]` will receive events for new messages
  sent to that channel while the user is subscribed to that
  channel. The client will not receive any message events at all
  if the user is not subscribed to `"Denmark"`.
  
  Newly created bot users are not usually subscribed to any
  channels, so bots using this API need to be
  [subscribed](/api/subscribe) to any channels whose messages
  you'd like them to process using this endpoint.
  
  See the `all_public_streams` parameter for how to process all
  public channel messages in an organization.
  
  **Changes**: See [changes section](/api/construct-narrow#changes)
  of search/narrow filter documentation.
  
  
  default: []
  
  Example:
  
  ```json
  [
    [
      "channel",
      "Denmark"
    ]
  ]
  ```

- `all_public_streams` (optional)
  Reference: [AllPublicChannels](/api/models/allpublicchannels.md); Type: AllPublicChannels
  
  Whether you would like to request message events from all public
  channels. Useful for workflow bots that you'd like to see all new messages
  sent to public channels. (You can also subscribe the user to private channels).
  
  
  default: false
  
  Example:
  
  ```json
  true
  ```

Responses:

- 200: Success

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/real-time' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'event_types=message&narrow=channel%2CDenmark&all_public_streams=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/real-time', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'event_types=message&narrow=channel%2CDenmark&all_public_streams=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/real-time',
    data='event_types=message&narrow=channel%2CDenmark&all_public_streams=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
