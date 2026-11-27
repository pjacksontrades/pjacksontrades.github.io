# Delete a message

`DELETE /messages/{message_id}`

Permanently delete a message.

This API corresponds to the [delete a message completely][delete-completely]
feature documented in the Zulip help center.

A user must be able to access the content of a message in order to delete it.
See [channel permissions](/help/channel-permissions) for more information
about content access for channel messages. For direct messages, the user
must have received or sent the direct message to have content access.

See [restricting message deletion](/help/restrict-message-editing-and-deletion)
for documentation on when users are allowed to delete messages.

The relevant realm settings in the API that are related to the above linked
documentation on when users are allowed to delete messages are:

- `realm_can_delete_any_message_group`
- `realm_can_delete_own_message_group`
- `realm_can_set_delete_message_policy_group`
- `realm_message_content_delete_limit_seconds`

The relevant per-channel permission settings in the API that are related to the
above linked documentation on when users are allowed to delete messages in a
specific channel are:

- `can_delete_any_message_group`
- `can_delete_own_message_group`

More details about these realm and channel settings can be found in the
[`POST /register`](/api/register-queue) response.

**Changes**: Prior to Zulip 10.0 (feature level 281), only organization
administrators had permission to permanently delete a message.

[delete-completely]: /help/delete-a-message#delete-a-message-completely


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
    Reference: [InvalidMessageError](/api/models/invalidmessageerror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the specified message does not exist:
    

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the user making the query does not
    have permission to delete the message:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "You don't have permission to delete this message",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/messages/43'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/43', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/messages/43')
print(response.text)
```
