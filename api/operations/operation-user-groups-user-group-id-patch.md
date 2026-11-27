# Update a user group

`PATCH /user_groups/{user_group_id}`

Update the name, description or any of the permission settings
of a [user group](/help/user-groups).

This endpoint is also used to reactivate a user group.

Note that while permissions settings of deactivated groups can
be edited by this API endpoint, and those permissions settings
do affect the ability to modify the deactivated group and its
membership, the deactivated group itself cannot be mentioned
or used in the value of any permission without first being reactivated.

**Changes**: Prior to Zulip 12.0 (feature level 496), bot
users were not permitted to call this endpoint.

Starting with Zulip 11.0 (feature level 386), this
endpoint can be used to reactivate a user group.

Prior to Zulip 10.0 (feature level 340), only the name field
of deactivated groups could be modified.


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

- `user_group_id` (path, integer, required) - The ID of the target user group.

  Type: integer

Request body: application/x-www-form-urlencoded

Type: object

- `name` (optional)
  Type: string
  
  The new name of the group.
  
  **Changes**: Before Zulip 7.0 (feature level 165), this was
  a required field.
  
  
  Example:
  
  ```json
  "marketing team"
  ```

- `description` (optional)
  Type: string
  
  The new description of the group.
  
  **Changes**: Before Zulip 7.0 (feature level 165), this was
  a required field.
  
  
  Example:
  
  ```json
  "The marketing team."
  ```

- `can_add_members_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to add members to this user group
    expressed as an [update to a group-setting value][update-group-setting].
    
    **Changes**: New in Zulip 10.0 (feature level 305). Previously, this
    permission was controlled by the `can_manage_group` setting.
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 11
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_join_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to join this user group
    expressed as an [update to a group-setting value][update-group-setting].
    
    **Changes**: New in Zulip 10.0 (feature level 301).
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 11
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_leave_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to leave this user group
    expressed as an [update to a group-setting value][update-group-setting].
    
    **Changes**: New in Zulip 10.0 (feature level 308).
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 15
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_manage_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to [manage this user group][manage-user-groups]
    expressed as an [update to a group-setting value][update-group-setting].
    
    This setting cannot be set to `"role:internet"` and `"role:everyone"`
    [system groups][system-groups].
    
    **Changes**: New in Zulip 10.0 (feature level 283).
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    [manage-user-groups]: /help/manage-user-groups
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 11
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_mention_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to [mention this group][mentions],
    expressed as an [update to a group-setting value][update-group-setting].
    
    This setting cannot be set to `"role:internet"` and `"role:owners"`
    [system groups][system-groups].
    
    **Changes**: In Zulip 9.0 (feature level 260), this parameter was
    updated to only accept an object with the `old` and `new` fields
    described below. Prior to this feature level, this parameter could be
    either of the two forms of a [group-setting value][setting-values].
    
    Before Zulip 9.0 (feature level 258), this parameter could only be the
    integer form of a [group-setting value][setting-values].
    
    Before Zulip 8.0 (feature level 198), this parameter was named
    `can_mention_group_id`.
    
    New in Zulip 8.0 (feature level 191). Previously, groups could be
    mentioned only if they were not [system groups][system-groups].
    
    [mentions]: /help/mention-a-user-or-group
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    [setting-values]: /api/group-setting-values
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 11
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `can_remove_members_group` (optional)
  Type: any & GroupSettingValueUpdate
  
  allOf:
    Type: any
    
    The set of users who have permission to remove members from this user group
    expressed as an [update to a group-setting value][update-group-setting].
    
    **Changes**: New in Zulip 10.0 (feature level 324). Previously, this
    permission was controlled by the `can_manage_group` setting.
    
    [update-group-setting]: /api/group-setting-values#updating-group-setting-values
    [system-groups]: /api/group-setting-values#system-groups
    
    
    Example:
    
    ```json
    {
      "new": {
        "direct_members": [
          10
        ],
        "direct_subgroups": [
          11
        ]
      },
      "old": 11
    }
    ```
  
    Reference: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md); Type: GroupSettingValueUpdate

- `deactivated` (optional)
  Type: boolean
  
  A deactivated user group can be reactivated by passing this
  parameter as `false`.
  
  Passing `true` does nothing as user group is deactivated
  using [`POST /user_groups/{user_group_id}/deactivate`](deactivate-user-group)
  endpoint.
  
  **Changes**: New in Zulip 11.0 (feature level 386).
  
  
  Example:
  
  ```json
  false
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
  
  An example JSON response when the user group ID is invalid:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Invalid user group",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/user_groups/38' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=marketing%20team&description=The%20marketing%20team.&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&deactivated=false'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups/38', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=marketing%20team&description=The%20marketing%20team.&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&deactivated=false',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/user_groups/38',
    data='name=marketing%20team&description=The%20marketing%20team.&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=15&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&new=%5Bobject%20Object%5D&old=11&deactivated=false'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
