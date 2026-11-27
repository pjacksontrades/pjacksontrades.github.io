# Update your status

`POST /users/me/status`

Change your [status](/help/status-and-availability).

A request to this endpoint will only change the parameters passed.
For example, passing just `status_text` requests a change in the status
text, but will leave the status emoji unchanged.

Clients that wish to set the user's status to a specific value should
pass all supported parameters.

**Changes**: In Zulip 5.0 (feature level 86), added support for
`emoji_name`, `emoji_code`, and `reaction_type` parameters.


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

- `status_text` (optional)
  Type: string
  
  The text content of the status message. Sending the empty string
  will clear the user's status.
  
  **Note**: The limit on the size of the message is 60 Unicode code points.
  
  
  Example:
  
  ```json
  "on vacation"
  ```

- `away` (optional)
  Type: boolean
  
  Whether the user should be marked as "away".
  
  **Changes**: Deprecated in Zulip 6.0 (feature level 148);
  starting with that feature level, `away` is a legacy way to
  access the user's `presence_enabled` setting, with
  `away = !presence_enabled`. To be removed in a future release.
  
  
  deprecated: true
  
  Example:
  
  ```json
  true
  ```

- `emoji_name` (optional)
  Type: string
  
  The name for the emoji to associate with this status.
  
  **Changes**: New in Zulip 5.0 (feature level 86).
  
  
  Example:
  
  ```json
  "car"
  ```

- `emoji_code` (optional)
  Type: string
  
  A unique identifier, defining the specific emoji codepoint requested,
  within the namespace of the `reaction_type`.
  
  **Changes**: New in Zulip 5.0 (feature level 86).
  
  
  Example:
  
  ```json
  "1f697"
  ```

- `reaction_type` (optional)
  Type: string
  
  A string indicating the type of emoji. Each emoji `reaction_type`
  has an independent namespace for values of `emoji_code`.
  
  Must be one of the following values:
  
  - `unicode_emoji` : In this namespace, `emoji_code` will be a
    dash-separated hex encoding of the sequence of Unicode codepoints
    that define this emoji in the Unicode specification.
  
  - `realm_emoji` : In this namespace, `emoji_code` will be the ID of
    the uploaded [custom emoji](/help/custom-emoji).
  
  - `zulip_extra_emoji` : These are special emoji included with Zulip.
    In this namespace, `emoji_code` will be the name of the emoji (e.g.
    "zulip").
  
  **Changes**: New in Zulip 5.0 (feature level 86).
  
  
  Example:
  
  ```json
  "unicode_emoji"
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

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response when no changes were requested:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Client did not pass any new values.",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response when the
    `status_text` message exceeds the limit of
    60 characters:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "status_text is too long (limit: 60 characters)",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response when `emoji_name` is not specified
    but `emoji_code` or `reaction_type` is specified:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Client must pass emoji_name if they pass either emoji_code or reaction_type.",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response when the emoji name does not exist:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Emoji 'invalid' does not exist",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response when the emoji name is invalid:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Invalid emoji name.",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response when the custom emoji is invalid:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Invalid custom emoji.",
      "code": "BAD_REQUEST"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/status' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'status_text=on%20vacation&away=true&emoji_name=car&emoji_code=1f697&reaction_type=unicode_emoji'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/status', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'status_text=on%20vacation&away=true&emoji_name=car&emoji_code=1f697&reaction_type=unicode_emoji',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/users/me/status',
    data='status_text=on%20vacation&away=true&emoji_name=car&emoji_code=1f697&reaction_type=unicode_emoji'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
