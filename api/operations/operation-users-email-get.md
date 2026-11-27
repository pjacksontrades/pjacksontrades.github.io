# Get a user by email

`GET /users/{email}`

Fetch details for a single user in the organization given a Zulip
API email address.

You can also fetch details on [all users in the organization](/api/get-users)
or [by user ID](/api/get-user).

Fetching by user ID is generally recommended when possible,
as a user might [change their email address](/help/change-your-email-address)
or change their [email address visibility](/help/configure-email-visibility),
either of which could change the client's ability to look them up by that
email address.

**Changes**: In Zulip 12.0 (feature level 437), fixed a bug
dating to feature level 232, which caused guest users to
receive fake backwards-compatibility users in the format
intended for clients using `POST /register` without the
`user_list_incomplete` client capability.

Starting with Zulip 10.0 (feature level 302), the real email
address can be used in the `email` parameter and will fetch the target user's
data if and only if the target's email visibility setting permits the requester
to see the email address.
The dummy email addresses of the form `user{id}@{realm.host}` still work, and
will now work for **all** users, via identifying them by the embedded user ID.

New in Zulip Server 4.0 (feature level 39).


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

- `email` (path, string, required) - The email address of the user to fetch. Two forms are supported:

- The real email address of the user (`delivery_email`). The lookup will
  succeed if and only if the user exists and their email address visibility
  setting permits the client to see the email address.

- The dummy Zulip API email address of the form `user{user_id}@{realm_host}`. This
  is identical to simply [getting user by ID](/api/get-user). If the server or
  realm change domains, the dummy email address used has to be adjustment to
  match the new realm domain. This is legacy behavior for
  backwards-compatibility, and will be removed in a future release.

**Changes**: Starting with Zulip 10.0 (feature level 302), lookups by real email
address match the semantics of the target's email visibility setting and dummy
email addresses work for all users, independently of their email visibility
setting.

Previously, lookups were done only using the Zulip API email addresses.

  Type: string

- `client_gravatar` (query, boolean, optional) - Whether the client supports computing gravatars URLs. If
enabled, `avatar_url` will be included in the response only
if there is a Zulip avatar, and will be `null` for users who
are using gravatar as their avatar. This option
significantly reduces the compressed size of user data,
since gravatar URLs are long, random strings and thus do not
compress well. The `client_gravatar` field is set to `true` if
clients can compute their own gravatars.

**Changes**: The default value of this parameter was `false`
prior to Zulip 5.0 (feature level 92).

  Type: boolean
  
  default: true

- `include_custom_profile_fields` (query, boolean, optional) - Whether the client wants [custom profile field](/help/custom-profile-fields)
data to be included in the response.

**Changes**: New in Zulip 2.1.0. Previous versions do not offer these
data via the API.

  Type: boolean
  
  default: false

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
    "user": {
      "date_joined": "2019-10-20T07:50:53.729659+00:00",
      "full_name": "King Hamlet",
      "is_guest": false,
      "profile_data": {
        "1": {
          "value": "+0-11-23-456-7890",
          "rendered_value": "<p>+0-11-23-456-7890</p>"
        },
        "2": {
          "value": "I am:\n* The prince of Denmark\n* Nephew to the usurping Claudius",
          "rendered_value": "<p>I am:</p>\n<ul>\n<li>The prince of Denmark</li>\n<li>Nephew to the usurping Claudius</li>\n</ul>"
        },
        "3": {
          "rendered_value": "<p>Dark chocolate</p>",
          "value": "Dark chocolate"
        },
        "4": {
          "value": "0"
        },
        "5": {
          "value": "1900-01-01"
        },
        "6": {
          "value": "https://blog.zulig.org"
        },
        "7": {
          "value": "[11]"
        },
        "8": {
          "value": "zulipbot"
        }
      },
      "user_id": 10,
      "is_bot": false,
      "bot_type": null,
      "timezone": "",
      "is_admin": false,
      "is_owner": false,
      "role": 400,
      "avatar_url": "https://secure.gravatar.com/avatar/6d8cad0fd00256e7b40691d27ddfd466?d=identicon&version=1",
      "is_active": true,
      "email": "hamlet@zulip.com",
      "delivery_email": null,
      "is_imported_stub": false
    }
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `user` (optional)
    Reference: [User](/api/models/user.md); Type: UserBase & any
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/users/iago%40zulip.com?client_gravatar=false&include_custom_profile_fields=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/iago%40zulip.com?client_gravatar=false&include_custom_profile_fields=true', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/users/iago%40zulip.com?client_gravatar=false&include_custom_profile_fields=true')
print(response.text)
```
