# Reorder channel folders

`PATCH /channel_folders`

Reorder the [channel folders](/help/channel-folders) in the user's
organization.

Channel folders are displayed in Zulip UI in order; this endpoint allows
administrative settings UI to change the ordering of channel folders.

This endpoint is used to implement the dragging feature described in the
[manage channel folders documentation](/help/manage-channel-folders).

**Changes**: New in Zulip 11.0 (feature level 414).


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

- `order` (required)
  Type: Array<integer>
  
  A list of channel folder IDs representing the new order.
  
  This list must include the IDs of [all the organization's channel
  folders](/api/get-channel-folders), including archived folders.
  
  
  Example:
  
  ```json
  [
    2,
    1
  ]
  ```
  
  Items:
    Type: integer

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [JsonSuccess](/api/models/jsonsuccess.md)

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
    "result": "success"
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

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response when the order mapping is invalid:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Invalid order mapping",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/channel_folders' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'order=2&order=1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/channel_folders', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'order=2&order=1',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/channel_folders',
    data='order=2&order=1'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
