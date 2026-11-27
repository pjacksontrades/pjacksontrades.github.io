# Create BigBlueButton video call

`GET /calls/bigbluebutton/create`

Create a video call URL for a BigBlueButton video call.
Requires [BigBlueButton 2.4+](/integrations/big-blue-button)
to be configured on the Zulip server.

The acting user will be given the moderator role on the call.

**Changes**: Prior to Zulip 10.0 (feature level 337), every
user was given the moderator role on BigBlueButton calls, via
encoding a moderator password in the generated URLs.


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

- `meeting_name` (query, string, required) - Meeting name for the BigBlueButton video call.

  Type: string

- `voice_only` (query, boolean, optional) - Configures whether the call is voice-only; if true,
disables cameras for all users. Only the call
creator/moderator can edit this configuration.

**Changes**: New in Zulip 10.0 (feature level 337).

  Type: boolean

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
    "url": "/calls/bigbluebutton/join?meeting_id=%22zulip-something%22&password=%22something%22&checksum=%22somechecksum%22"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `url` (optional)
    Type: string
    
    The URL for the BigBlueButton video call.
    
    
    Example:
    
    ```json
    "/calls/bigbluebutton/join?meeting_id=%22zulip-something%22&password=%22something%22&name=%22your_meeting_name%22&checksum=%22somechecksum%22"
    ```
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/calls/bigbluebutton/create?meeting_name=test_channel%20meeting&voice_only=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/calls/bigbluebutton/create?meeting_name=test_channel%20meeting&voice_only=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/calls/bigbluebutton/create?meeting_name=test_channel%20meeting&voice_only=true')
print(response.text)
```
