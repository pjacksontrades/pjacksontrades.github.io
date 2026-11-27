# Update a user by email

`PATCH /users/{email}`

Administrative endpoint to update the details of another user in the organization by their email address.
Works the same way as [`PATCH /users/{user_id}`](/api/update-user) but fetching the target user by their
real email address.

The requester needs to have permission to view the target user's real email address, subject to the
user's email address visibility setting. Otherwise, the dummy address of the format
`user{id}@{realm.host}` needs be used. This follows the same rules as `GET /users/{email}`.

**Changes**: New in Zulip 10.0 (feature level 313).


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

- `email` (path, string, required) - The email address of the user, specified following the same rules as
[`GET /users/{email}`](/api/get-user-by-email).

  Type: string

Request body: application/x-www-form-urlencoded

Type: object

- `full_name` (optional)
  Type: string
  
  The user's full name.
  
  **Changes**: Removed unnecessary JSON-encoding of this parameter in
  Zulip 5.0 (feature level 106).
  
  
  Example:
  
  ```json
  "NewName"
  ```

- `role` (optional)
  Type: integer
  
  New [role](/api/roles-and-permissions) for the user. Roles are encoded as:
  
  - Organization owner: 100
  - Organization administrator: 200
  - Organization moderator: 300
  - Member: 400
  - Guest: 600
  
  Only organization owners can add or remove the owner role.
  
  The owner role cannot be removed from the only organization owner.
  
  **Changes**: New in Zulip 3.0 (feature level 8), replacing the previous
  pair of `is_admin` and `is_guest` boolean parameters. Organization moderator
  role added in Zulip 4.0 (feature level 60).
  
  
  Example:
  
  ```json
  400
  ```

- `profile_data` (optional)
  Type: Array<ProfileDataUpdate>
  
  An array of objects describing updates to the [custom profile
  field](/help/custom-profile-fields) data for the user.
  
  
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

- `new_email` (optional)
  Type: string
  
  New email address for the user. Requires the user making the request
  to be an organization owner and additionally have the `.can_change_user_emails`
  special permission.
  
  **Changes**: New in Zulip 10.0 (feature level 285).
  
  
  Example:
  
  ```json
  "username@example.com"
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
  
  A typical unsuccessful JSON response:
  
  
  Example:
  
  ```json
  {
    "result": "error",
    "msg": "Guests cannot be organization administrators",
    "code": "BAD_REQUEST"
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/users/hamlet%40zulip.com' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'full_name=NewName&role=400&profile_data=%5Bobject%20Object%5D&profile_data=%5Bobject%20Object%5D&new_email=username%40example.com'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/hamlet%40zulip.com', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'full_name=NewName&role=400&profile_data=%5Bobject%20Object%5D&profile_data=%5Bobject%20Object%5D&new_email=username%40example.com',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/users/hamlet%40zulip.com',
    data='full_name=NewName&role=400&profile_data=%5Bobject%20Object%5D&profile_data=%5Bobject%20Object%5D&new_email=username%40example.com'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
