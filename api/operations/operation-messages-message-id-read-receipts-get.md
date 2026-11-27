# Get a message's read receipts

`GET /messages/{message_id}/read_receipts`

Returns a list containing the IDs for all users who have
marked the message as read (and whose privacy settings allow
sharing that information).

The list of users IDs will include any bots who have marked
the message as read via the API (providing a way for bots to
indicate whether they have processed a message successfully in
a way that can be easily inspected in a Zulip client). Bots
for which this behavior is not desired may disable the
`send_read_receipts` setting via the API.

It will never contain the message's sender.

**Changes**: New in Zulip 6.0 (feature level 137).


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
    "user_ids": [
      3,
      7,
      9
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `user_ids` (optional)
    Type: Array<integer>
    
    An array of IDs of users who have marked the target message as
    read and whose read status is available to the current user.
    
    The IDs of users who have disabled sending read receipts
    (`"send_read_receipts": false`) will never appear in the response,
    nor will the message's sender. Additionally, the IDs of any users
    who have been muted by the current user or who have muted the
    current user will not be included in the response.
    
    The current user's ID will appear if they have marked the target
    message as read.
    
    **Changes**: Prior to Zulip 6.0 (feature level 143), the IDs of
    users who have been muted by or have muted the current user were
    included in the response.
    
    
    Items:
      Type: integer
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [InvalidMessageError](/api/models/invalidmessageerror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical JSON response when attempting to access read receipts for
  a message ID that either does not exist or is not accessible to the
  current user:
  

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/messages/43/read_receipts'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/43/read_receipts', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/messages/43/read_receipts')
print(response.text)
```
