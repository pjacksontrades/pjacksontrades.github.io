# Get channel's email address

`GET /streams/{stream_id}/email_address`

Get email address of a channel.

Note that only users with permission to post messages in the channel
can access the channel's email address.

**Changes**: Prior to Zulip 12.0 (feature level 448), users without
permission to post messages in the channel could access the channel's email
if they had metadata access.

New in Zulip 8.0 (feature level 226).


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

- `sender_id` (query, integer, optional) - The ID of a user or bot which should appear as the sender when messages
are sent to the channel using the returned channel email address.

`sender_id` can be:

- ID of the current user.
- ID of the Email gateway bot. (Default value)
- ID of a bot owned by the current user.

**Changes**: New in Zulip 10.0 (feature level 335).

Previously, the sender was always Email gateway bot.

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
    "result": "success",
    "msg": "",
    "email": "test.af64447e9e39374841063747ade8e6b0.show-sender@testserver"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `email` (optional)
    Type: string
    
    Email address of the channel.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidChannelError](/api/models/invalidchannelerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when the requested channel does not exist,
  or where the user does not have permission to access the target channel:
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/streams/1/email_address?sender_id=1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/streams/1/email_address?sender_id=1', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/streams/1/email_address?sender_id=1')
print(response.text)
```
