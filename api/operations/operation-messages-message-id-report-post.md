# Report a message

`POST /messages/{message_id}/report`

Sends a notification to the organization's [moderation request
channel](/help/enable-moderation-requests), if it is configured, that
reports the targeted message for [review and moderation](/help/report-a-message).

Clients should check the `moderation_request_channel` realm setting to
decide whether to show the option to report messages in the UI.

If the `report_type` parameter value is `"other"`, the `description`
parameter is required. Clients should also enforce and communicate this
behavior in the UI.

**Changes**: Before Zulip 13.0 (feature level 511), this endpoint
did not return an error if the message report failed to be sent to the
moderation request channel.

New in Zulip 11.0 (feature level 382). This API builds on the
`moderation_request_channel` realm setting, which was added in
feature level 331.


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

- `message_id` (path, integer, required) - The target message's ID.

  Type: integer

Request body: application/x-www-form-urlencoded (required)

Type: object

- `report_type` (required)
  Type: string
  
  The reason that best describes why the current user is reporting the
  target message for moderation.
  
  Must be one of the `key` values in the `server_report_message_types`
  field in the [`POST /register`](/api/register-queue) response.
  
  **Changes**: Prior to Zulip 12.0 (feature level 435), the allowed
  values for this parameter were limited to: `"harassment"`,
  `"inappropriate"`, `"norms"`, `"other"`, `"spam"`.
  
  
  Example:
  
  ```json
  "harassment"
  ```

- `description` (optional)
  Type: string
  
  A short description with additional context about why the current user
  is reporting the target message for moderation.
  
  Clients should limit this string to 1000 Unicode code points.
  
  If the `report_type` parameter is `"other"`, this parameter is required,
  and its value cannot be an empty string.
  
  
  Example:
  
  ```json
  "This message insults and mocks Frodo, which is against the code of conduct."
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
  
  An example JSON error response for when the organization's moderation
  request channel is not configured:
  
  
  Example:
  
  ```json
  {
    "result": "error",
    "msg": "Moderation request channel must be specified to enable message reporting.",
    "code": "BAD_REQUEST"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/messages/43/report' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'report_type=harassment&description=This%20message%20insults%20and%20mocks%20Frodo%2C%20which%20is%20against%20the%20code%20of%20conduct.'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/43/report', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'report_type=harassment&description=This%20message%20insults%20and%20mocks%20Frodo%2C%20which%20is%20against%20the%20code%20of%20conduct.',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/messages/43/report',
    data='report_type=harassment&description=This%20message%20insults%20and%20mocks%20Frodo%2C%20which%20is%20against%20the%20code%20of%20conduct.'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
