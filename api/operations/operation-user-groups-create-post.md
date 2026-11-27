# Create a user group

`POST /user_groups/create`

Create a new [user group](/help/user-groups).

**Changes**: Prior to Zulip 12.0 (feature level 496), bot
users were not permitted to call this endpoint.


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
  
  The name of the user group.
  
  
  Example:
  
  ```json
  "marketing"
  ```

- `description` (required)
  Type: string
  
  The description of the user group.
  
  
  Example:
  
  ```json
  "The marketing team."
  ```

- `members` (required)
  Type: Array<integer>
  
  An array containing the user IDs of the initial members for the
  new user group.
  
  
  Example:
  
  ```json
  [
    1,
    2,
    3,
    4
  ]
  ```
  
  Items:
    Type: integer

- `subgroups` (optional)
  Type: Array<integer>
  
  An array containing the IDs of the initial subgroups for the new
  user group.
  
  User can add subgroups to the new group irrespective of other
  permissions for the new group.
  
  **Changes**: New in Zulip 10.0 (feature level 311).
  
  
  Example:
  
  ```json
  [
    11
  ]
  ```
  
  Items:
    Type: integer

- `can_add_members_group` (optional)
  Type: any & integer | object
  
  Example:
  
  ```json
  11
  ```
  
  allOf:
    Type: any
    
    A [group-setting value][setting-values] defining the set of users who
    have permission to add members to this user group.
    
    **Changes**: New in Zulip 10.0 (feature level 305). Previously, this
    permission was controlled by the `can_manage_group` setting.
    
    [setting-values]: /api/group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

- `can_join_group` (optional)
  Type: any & integer | object
  
  Example:
  
  ```json
  11
  ```
  
  allOf:
    Type: any
    
    A [group-setting value][setting-values] defining the set of users who
    have permission to join this user group.
    
    **Changes**: New in Zulip 10.0 (feature level 301).
    
    [setting-values]: /api/group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

- `can_leave_group` (optional)
  Type: any & integer | object
  
  Example:
  
  ```json
  15
  ```
  
  allOf:
    Type: any
    
    A [group-setting value][setting-values] defining the set of users who
    have permission to leave this user group.
    
    **Changes**: New in Zulip 10.0 (feature level 308).
    
    [setting-values]: /api/group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

- `can_manage_group` (optional)
  Type: any & integer | object
  
  Example:
  
  ```json
  11
  ```
  
  allOf:
    Type: any
    
    A [group-setting value][setting-values] defining the set of users who
    have permission to [manage this user group][manage-user-groups].
    
    This setting cannot be set to `"role:internet"` and `"role:everyone"`
    [system groups][system-groups].
    
    **Changes**: New in Zulip 10.0 (feature level 283).
    
    [setting-values]: /api/group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    [manage-user-groups]: /help/manage-user-groups
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

- `can_mention_group` (optional)
  Type: any & integer | object
  
  Example:
  
  ```json
  11
  ```
  
  allOf:
    Type: any
    
    A [group-setting value][setting-values] defining the set of users who
    have permission to [mention this user group][mentions].
    
    This setting cannot be set to `"role:internet"` and `"role:owners"`
    [system groups][system-groups].
    
    Before Zulip 9.0 (feature level 258), this parameter could only be the
    integer form of a [group-setting value][setting-values].
    
    Before Zulip 8.0 (feature level 198), this parameter was named
    `can_mention_group_id`.
    
    New in Zulip 8.0 (feature level 191). Previously, groups could be
    mentioned only if they were not [system groups][system-groups].
    
    [setting-values]: /api/group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    [mentions]: /help/mention-a-user-or-group
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

- `can_remove_members_group` (optional)
  Type: any & integer | object
  
  Example:
  
  ```json
  11
  ```
  
  allOf:
    Type: any
    
    A [group-setting value][setting-values] defining the set of users who
    have permission to remove members from this user group.
    
    **Changes**: New in Zulip 10.0 (feature level 324). Previously, this
    permission was controlled by the `can_manage_group` setting.
    
    [setting-values]: /api/group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

Responses:

- 200: A success response containing the unique ID of the user group.
This field provides a straightforward way to reference the
newly created user group.

**Changes**: New in Zulip 10.0 (feature level 317).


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
    "group_id": 123
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `group_id` (required)
    Type: integer
    
    The unique ID of the created user group.
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON error response for when the one of the users does not exist:
  
  
  Example:
  
  ```json
  {
    "result": "error",
    "code": "BAD_REQUEST",
    "msg": "Invalid user ID: 500"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/user_groups/create' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=marketing&description=The%20marketing%20team.&members=1&members=2&members=3&members=4&subgroups=11&can_add_members_group=11&can_join_group=11&can_leave_group=15&can_manage_group=11&can_mention_group=11&can_remove_members_group=11'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups/create', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=marketing&description=The%20marketing%20team.&members=1&members=2&members=3&members=4&subgroups=11&can_add_members_group=11&can_join_group=11&can_leave_group=15&can_manage_group=11&can_mention_group=11&can_remove_members_group=11',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/user_groups/create',
    data='name=marketing&description=The%20marketing%20team.&members=1&members=2&members=3&members=4&subgroups=11&can_add_members_group=11&can_join_group=11&can_leave_group=15&can_manage_group=11&can_mention_group=11&can_remove_members_group=11'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
