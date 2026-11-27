# Create a user

`POST /users`

Create a new user account via the API.

!!! warn ""

    **Note**: On Zulip Cloud, this feature is available only for
    organizations on a [Zulip Cloud Standard](https://zulip.com/plans/)
    or [Zulip Cloud Plus](https://zulip.com/plans/) plan. Administrators
    can request the required `can_create_users` permission for a bot or
    user by contacting [Zulip Cloud support][support] with an
    explanation for why it is needed. Self-hosted installations can
    toggle `can_create_users` on an account using the `manage.py
    change_user_role` [management command][management-commands].

**Changes**: Before Zulip 4.0 (feature level 36), this endpoint was
available to all organization administrators.

[support]: /help/contact-support
[management-commands]: https://zulip.readthedocs.io/en/latest/production/management-commands.html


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

- `email` (required)
  Type: string
  
  The email address of the new user.
  
  
  Example:
  
  ```json
  "username@example.com"
  ```

- `password` (required)
  Type: string
  
  The password of the new user.
  
  
  Example:
  
  ```json
  "abcd1234"
  ```

- `full_name` (required)
  Type: string
  
  The full name of the new user.
  
  
  Example:
  
  ```json
  "New User"
  ```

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
    "user_id": 25
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `user_id` (optional)
    Type: integer
    
    The ID assigned to the newly created user.
    
    **Changes**: New in Zulip 4.0 (feature level 30).
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical JSON response for when another user with the same
  email address already exists in the realm:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Email is already in use.",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'email=username%40example.com&password=abcd1234&full_name=New%20User'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'email=username%40example.com&password=abcd1234&full_name=New%20User',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/users',
    data='email=username%40example.com&password=abcd1234&full_name=New%20User'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
