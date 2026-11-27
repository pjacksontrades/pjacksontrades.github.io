# Create Webex video call

`POST /calls/webex/create`

Create a video call URL for a Webex video call.

Requires [Webex integration](/integrations/webex) to be configured
on the Zulip server.

Clients should confirm that the user has completed the OAuth process
with Webex and has a Webex token before attempting to create a video
call URL. See the `has_webex_token` field in the [`POST /register`
response](/api/register-queue), as well as the [`has_webex_token`
event type](/api/get-events#has_webex_token).

**Changes**: New in Zulip 12.0 (feature level 493).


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
    "url": "https://xxkk-7xpz.webex.com/xxkk-7xpz/j.php?MTID=mebb3ba1f366f683bcaec9d32773ce034"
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
    
    The URL for the Webex meeting.
    
    
    Example:
    
    ```json
    "https://xxkk-7xpz.webex.com/xxkk-7xpz/j.php?MTID=mebb3ba1f366f683bcaec9d32773ce034"
    ```
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/calls/webex/create'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/calls/webex/create', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/calls/webex/create')
print(response.text)
```
