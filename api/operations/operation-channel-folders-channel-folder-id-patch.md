# Update a channel folder

`PATCH /channel_folders/{channel_folder_id}`

Update the name or description of a [channel folder](/help/channel-folders)
with the specified ID.

This endpoint is also used to archive or unarchive the specified channel
folder.

**Changes**: New in Zulip 11.0 (feature level 389).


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

- `channel_folder_id` (path, integer, required) - The ID of the target channel folder.

  Type: integer

Request body: application/x-www-form-urlencoded

Type: object

- `name` (optional)
  Type: string
  
  The new name of the channel folder.
  
  Clients should use the `max_channel_folder_name_length` returned
  by the [`POST /register`](/api/register-queue) endpoint to determine
  the maximum channel folder name length.
  
  Value cannot be an empty string.
  
  
  Example:
  
  ```json
  "backend"
  ```

- `description` (optional)
  Type: string
  
  The new description of the channel folder.
  
  Clients should use the `max_channel_folder_description_length`
  returned by the [`POST /register`](/api/register-queue) endpoint
  to determine the maximum channel folder description length.
  
  
  Example:
  
  ```json
  "Backend channels."
  ```

- `is_archived` (optional)
  Type: boolean
  
  Whether to archive or unarchive the channel folder.
  
  
  Example:
  
  ```json
  true
  ```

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
  
  An example JSON response when the channel folder ID is invalid:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Invalid channel folder ID",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/channel_folders/1' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=backend&description=Backend%20channels.&is_archived=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/channel_folders/1', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=backend&description=Backend%20channels.&is_archived=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/channel_folders/1',
    data='name=backend&description=Backend%20channels.&is_archived=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
