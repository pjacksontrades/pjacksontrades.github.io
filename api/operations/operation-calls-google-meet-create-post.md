# Create Google Meet video call

`POST /calls/google_meet/create`

Create a video call URL for a Google Meet video call.

Requires the [Google Meet integration](/integrations/google-meet) to be
configured on the Zulip server.

Clients should confirm that the user has completed the OAuth process
with Google and has a Google Meet token before attempting to create a
video call URL. See the `has_google_meet_token` field in the [`POST
/register` response](/api/register-queue), as well as the
[`has_google_meet_token` event type](/api/get-events#has_google_meet_token).

**Changes**: New in Zulip 13.0 (feature level 514).


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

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
    "url": "https://meet.google.com/abc-mnop-xyz"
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
    
    The URL for the Google Meet video call.
    
    
    Example:
    
    ```json
    "https://meet.google.com/abc-mnop-xyz"
    ```
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/calls/google_meet/create'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/calls/google_meet/create', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/calls/google_meet/create')
print(response.text)
```
