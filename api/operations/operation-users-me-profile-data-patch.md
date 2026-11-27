# Update your profile data

`PATCH /users/me/profile_data`

Update the current user's [profile data](/help/edit-your-profile) for
one or more of the [custom profile fields](/help/custom-profile-fields)
configured in the organization.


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

- `data` (required)
  Type: Array<ProfileDataUpdate>
  
  An array of objects describing updates to the custom profile
  field data for the user.
  
  
  Example:
  
  ```json
  [
    {
      "id": 4,
      "value": "0"
    },
    {
      "id": 5,
      "value": "1909-04-05"
    }
  ]
  ```
  
  Items:
    Reference: [ProfileDataUpdate](/api/models/profiledataupdate.md); Type: ProfileDataUpdate

Additional properties: false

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
    
    An example JSON error response when editing custom profile fields
    is restricted in the organization:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "You are not allowed to change this field. Contact an administrator to update it.",
      "code": "BAD_REQUEST"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON error response when a custom profile field
    ID does not exist:
    
    
    Example:
    
    ```json
    {
      "result": "error",
      "msg": "Field id 99 not found.",
      "code": "BAD_REQUEST"
    }
    ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/users/me/profile_data' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'data=%5Bobject%20Object%5D&data=%5Bobject%20Object%5D'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/profile_data', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'data=%5Bobject%20Object%5D&data=%5Bobject%20Object%5D',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/users/me/profile_data',
    data='data=%5Bobject%20Object%5D&data=%5Bobject%20Object%5D'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
