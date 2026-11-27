# Get channel folders

`GET /channel_folders`

Fetches all of the [channel folders](/help/channel-folders) in the
organization, sorted by the `order` field.

**Changes**: Before Zulip 11.0 (feature level 414), the list of channel
folders was sorted by ID as the `order` field didn't exist.

New in Zulip 11.0 (feature level 389).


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

- `include_archived` (optional)
  Type: boolean
  
  Whether to include archived channel folders in the response.
  
  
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
    "result": "success",
    "channel_folders": [
      {
        "description": "Channels for frontend discussions",
        "rendered_description": "<p>Channels for frontend discussions</p>",
        "id": 1,
        "creator_id": 1,
        "date_created": 1691057093,
        "name": "Frontend",
        "is_archived": false
      },
      {
        "description": "Channels for **backend** discussions",
        "rendered_description": "<p>Channels for <strong>backend</strong> discussions</p>",
        "id": 2,
        "creator_id": 1,
        "date_created": 1791057093,
        "name": "Backend",
        "is_archived": false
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
  
  - `channel_folders` (optional)
    Type: Array<ChannelFolder>
    
    A list of channel folder objects.
    
    
    Items:
      Reference: [ChannelFolder](/api/models/channelfolder.md); Type: ChannelFolder
      
      Object containing the channel folder's attributes.
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/channel_folders' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'include_archived=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/channel_folders', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'include_archived=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get(
    'https://example.zulipchat.com/api/v1/channel_folders',
    data='include_archived=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
