# Get user groups

`GET /user_groups`

Fetches all of the user groups in the organization.

!!! warn ""

    **Note**: This endpoint is not available to
    [guest users](/help/user-roles).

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

Request body: application/x-www-form-urlencoded

Type: object

- `include_deactivated_groups` (optional)
  Type: boolean
  
  Whether to include deactivated user groups in the response.
  
  **Changes**: In Zulip 10.0 (feature level 294), renamed
  `allow_deactivated` to `include_deactivated_groups`.
  
  New in Zulip 10.0 (feature level 290). Previously, deactivated
  user groups did not exist and thus would never be included in
  the response.
  
  
  default: false
  
  Example:
  
  ```json
  true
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
    "user_groups": [
      {
        "description": "Owners of this organization",
        "id": 1,
        "creator_id": null,
        "date_created": null,
        "name": "role:owners",
        "members": [
          1
        ],
        "direct_subgroup_ids": [],
        "is_system_group": true,
        "can_add_members_group": 16,
        "can_join_group": 16,
        "can_leave_group": 15,
        "can_manage_group": 16,
        "can_mention_group": 11,
        "can_remove_members_group": 16
      },
      {
        "description": "Administrators of this organization, including owners",
        "id": 2,
        "creator_id": null,
        "date_created": null,
        "name": "role:administrators",
        "members": [
          2
        ],
        "direct_subgroup_ids": [
          1
        ],
        "is_system_group": true,
        "can_add_members_group": 17,
        "can_join_group": 17,
        "can_leave_group": 15,
        "can_manage_group": 17,
        "can_mention_group": 12,
        "can_remove_members_group": 16
      },
      {
        "description": "Characters of Hamlet",
        "id": 3,
        "creator_id": null,
        "date_created": 1717484476,
        "name": "hamletcharacters",
        "members": [
          3,
          4
        ],
        "direct_subgroup_ids": [],
        "is_system_group": false,
        "can_add_members_group": 20,
        "can_join_group": 20,
        "can_leave_group": 15,
        "can_manage_group": 20,
        "can_mention_group": 13,
        "can_remove_members_group": 16
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `user_groups` (optional)
    Type: Array<object>
    
    A list of `user_group` objects.
    
    
    Items:
      Type: object
      
      - `description` (optional)
        Type: string
        
        The human-readable description of the user group.
        
      
      - `id` (optional)
        Type: integer
        
        The user group's integer ID.
        
      
      - `date_created` (optional)
        Type: integer; nullable
        
        The UNIX timestamp for when the user group was created, in UTC seconds.
        
        A `null` value means the user group has no recorded date, which is often
        because the group predates the metadata being tracked starting in Zulip 8.0,
        or because it was created via a data import tool
        or [management command][management-commands].
        
        **Changes**: New in Zulip 10.0 (feature level 292).
        
        [management-commands]: https://zulip.readthedocs.io/en/latest/production/management-commands.html
        
      
      - `creator_id` (optional)
        Type: integer; nullable
        
        The ID of the user who created this user group.
        
        A `null` value means the user group has no recorded creator, which is often
        because the group predates the metadata being tracked starting in Zulip 8.0,
        or because it was created via a data import tool
        or [management command][management-commands].
        
        **Changes**: New in Zulip 10.0 (feature level 292).
        
        [management-commands]: https://zulip.readthedocs.io/en/latest/production/management-commands.html
        
      
      - `members` (optional)
        Type: Array<integer>
        
        The integer user IDs of the user group's members, which
        are guaranteed to be non-deactivated users in the organization.
        
        **Changes**: Prior to Zulip 10.0 (feature level 303), this
        list also included deactivated users who were members of
        the user group before being deactivated.
        
        
        Items:
          Type: integer
      
      - `direct_subgroup_ids` (optional)
        Type: Array<integer>
        
        The integer user group IDs of the direct subgroups.
        
        **Changes**: New in Zulip 6.0 (feature level 131).
        Introduced in feature level 127 as `subgroups`, but
        clients can ignore older events as this feature level
        predates subgroups being fully implemented.
        
        
        Items:
          Type: integer
      
      - `name` (optional)
        Type: string
        
        User group name.
        
      
      - `is_system_group` (optional)
        Type: boolean
        
        Whether the user group is a system group which cannot be
        modified by users.
        
        **Changes**: New in Zulip 5.0 (feature level 93).
        
      
      - `can_add_members_group` (optional)
        Type: integer | object & any
        
        allOf:
          Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
        
          Type: any
          
          A [group-setting value][setting-values] defining the set of users who
          have permission to add members to this user group.
          
          **Changes**: New in Zulip 10.0 (feature level 305). Previously, this
          permission was controlled by the `can_manage_group` setting.
          
          Will be one of the following:
          
          [setting-values]: /api/group-setting-values
          
      
      - `can_join_group` (optional)
        Type: integer | object & any
        
        allOf:
          Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
        
          Type: any
          
          A [group-setting value][setting-values] defining the set of users who
          have permission to join this user group.
          
          **Changes**: New in Zulip 10.0 (feature level 301).
          
          Will be one of the following:
          
          [setting-values]: /api/group-setting-values
          
      
      - `can_leave_group` (optional)
        Type: integer | object & any
        
        allOf:
          Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
        
          Type: any
          
          A [group-setting value][setting-values] defining the set of users who
          have permission to leave this user group.
          
          **Changes**: New in Zulip 10.0 (feature level 308).
          
          Will be one of the following:
          
          [setting-values]: /api/group-setting-values
          
      
      - `can_manage_group` (optional)
        Type: integer | object & any
        
        allOf:
          Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
        
          Type: any
          
          A [group-setting value][setting-values] defining the set of users who
          have permission to [manage this user group][manage-user-groups].
          
          **Changes**: New in Zulip 10.0 (feature level 283).
          
          Will be one of the following:
          
          [setting-values]: /api/group-setting-values
          [manage-user-groups]: /help/manage-user-groups
          
      
      - `can_mention_group` (optional)
        Type: integer | object & any
        
        allOf:
          Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
        
          Type: any
          
          A [group-setting value][setting-values] defining the set of users who
          have permission to [mention this user group][mentions].
          
          **Changes**: Before Zulip 9.0 (feature level 258), this setting was
          always the integer form of a [group-setting value][setting-values].
          
          Before Zulip 8.0 (feature level 198), this setting was named
          `can_mention_group_id`.
          
          New in Zulip 8.0 (feature level 191). Previously, groups could be
          mentioned only if they were not [system groups][system-groups].
          
          Will be one of the following:
          
          [setting-values]: /api/group-setting-values
          [system-groups]: /api/group-setting-values#system-groups
          [mentions]: /help/mention-a-user-or-group
          
      
      - `can_remove_members_group` (optional)
        Type: integer | object & any
        
        allOf:
          Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object
        
          Type: any
          
          A [group-setting value][setting-values] defining the set of users who
          have permission to remove members from this user group.
          
          **Changes**: New in Zulip 10.0 (feature level 324). Previously, this
          permission was controlled by the `can_manage_group` setting.
          
          Will be one of the following:
          
          [setting-values]: /api/group-setting-values
          
      
      - `deactivated` (optional)
        Type: boolean
        
        Whether the user group is deactivated. Deactivated groups
        cannot be used as a subgroup of another group or used for
        any other purpose.
        
        **Changes**: New in Zulip 10.0 (feature level 290).
        
      
      Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/user_groups' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'include_deactivated_groups=true'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/user_groups', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'include_deactivated_groups=true',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get(
    'https://example.zulipchat.com/api/v1/user_groups',
    data='include_deactivated_groups=true'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
