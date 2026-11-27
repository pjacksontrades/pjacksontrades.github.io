# Delete a custom profile field

`DELETE /realm/profile_fields/{field_id}`

Delete a [custom profile field](/help/custom-profile-fields) in
the user's organization.

This will also permanently delete any value configured for the
custom profile field from every user profile in the database.
Therefore, it's recommended that clients warn the active user of
the related data removal before submitting the request, e.g.,
notify them of how many users will have their profile data
deleted as a result of deleting the custom profile field.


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

- `field_id` (path, integer, required) - The ID of the target custom profile field.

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
  
  A typical failed JSON response for when there is no custom profile
  field with the requested ID:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Field id 4 not found.",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/realm/profile_fields/4'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/profile_fields/4', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/realm/profile_fields/4')
print(response.text)
```
