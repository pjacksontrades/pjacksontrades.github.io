# Get a channel by ID

`GET /streams/{stream_id}`

Fetch details for the channel with the ID `stream_id`.

**Changes**: Before Zulip 12.0 (feature level 480), this
endpoint was not supported for archived channels.

New in Zulip 6.0 (feature level 132).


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
    "stream": {
      "description": "A Scandinavian country",
      "first_message_id": 1,
      "folder_id": 1,
      "is_recently_active": true,
      "history_public_to_subscribers": true,
      "date_created": 1691057093,
      "creator_id": null,
      "invite_only": false,
      "is_announcement_only": false,
      "is_archived": false,
      "is_web_public": false,
      "message_retention_days": null,
      "default_push_notifications": false,
      "name": "Denmark",
      "rendered_description": "<p>A Scandinavian country</p>",
      "stream_id": 7,
      "stream_post_policy": 1,
      "can_add_subscribers_group": 2,
      "can_remove_subscribers_group": 2,
      "can_subscribe_group": 2,
      "stream_weekly_traffic": null,
      "subscriber_count": 12
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `stream` (optional)
    Reference: [BasicChannel](/api/models/basicchannel.md); Type: BasicChannelBase & any
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidChannelError](/api/models/invalidchannelerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the channel ID is not valid:
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/streams/1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/streams/1', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/streams/1')
print(response.text)
```
