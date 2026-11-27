# Create a channel folder

`POST /channel_folders/create`

Create a new [channel folder](/help/channel-folders).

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

Request body: application/x-www-form-urlencoded (required)

Type: object

- `name` (required)
  Type: string
  
  The name of the channel folder.
  
  Clients should use the `max_channel_folder_name_length` returned
  by the [`POST /register`](/api/register-queue) endpoint to determine
  the maximum channel folder name length.
  
  Value cannot be an empty string.
  
  
  Example:
  
  ```json
  "marketing"
  ```

- `description` (optional)
  Type: string
  
  The description of the channel folder.
  
  Clients should use the `max_channel_folder_description_length`
  returned by the [`POST /register`](/api/register-queue) endpoint
  to determine the maximum channel folder description length.
  
  Note that this parameter must be passed as part of the request,
  but can be an empty string if no description for the new channel
  folder is desired.
  
  
  Example:
  
  ```json
  "Channels for marketing."
  ```

Responses:

- 200: A success response containing the unique ID of the channel folder.
This field provides a straightforward way to reference the
newly created channel folder.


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
    "channel_folder_id": 12
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `channel_folder_id` (required)
    Type: integer
    
    The unique ID of the created channel folder.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  Error when the user does not have permission
  to create a channel folder:
  
  
  Example:
  
  ```json
  {
    "result": "error",
    "msg": "Must be an organization administrator",
    "code": "UNAUTHORIZED_PRINCIPAL"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/channel_folders/create' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=marketing&description=Channels%20for%20marketing.'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/channel_folders/create', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=marketing&description=Channels%20for%20marketing.',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/channel_folders/create',
    data='name=marketing&description=Channels%20for%20marketing.'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
