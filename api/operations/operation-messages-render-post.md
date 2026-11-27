# Render a message

`POST /messages/render`

Render a message to HTML.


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

- `populate_url_embed_data` (optional)
  Type: boolean
  
  Whether the server should populate
  [URL embed data](/help/image-video-and-website-previews)
  for the links in `content`: data the server already has is
  included in `rendered`, and the rest is fetched
  asynchronously. If that changes the rendered content, it is
  delivered to the requesting user via a
  [`url_embed_data` event](/api/get-events#url_embed_data), so
  that a client displaying the rendered content can live-update
  it. See the event's documentation for when it is not sent.
  
  Only links that would get URL embeds if `content` were sent
  as a message are populated. For example, links to websites
  are not populated for bots, or if the organization has
  disabled website previews.
  
  **Changes**: New in Zulip 13.0 (feature level 513).
  
  
  default: false
  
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
    "rendered": "<p><strong>foo</strong></p>",
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `rendered` (optional)
    Type: string
    
    The rendered HTML.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/messages/render' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'content=Hello&populate_url_embed_data=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/render', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'content=Hello&populate_url_embed_data=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/messages/render',
    data='content=Hello&populate_url_embed_data=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
