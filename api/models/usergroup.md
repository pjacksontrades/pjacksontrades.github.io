# UserGroup

Type: UserGroup

Object containing the user group's attributes.


Schema: [UserGroup](/api/models/usergroup.md)

- `name` (optional)
  Type: string
  
  The name of the user group.
  

- `date_created` (optional)
  Type: integer; nullable
  
  The UNIX timestamp for when the user group was created, in UTC seconds.
  
  A `null` value means the user group has no recorded date, which is often
  because the user group is very old, or because it was created via a data
  import tool or [management command][management-commands].
  
  **Changes**: New in Zulip 10.0 (feature level 292).
  [management-commands]: https://zulip.readthedocs.io/en/latest/production/management-commands.html
  

- `creator_id` (optional)
  Type: integer; nullable
  
  The ID of the user who created this user group.
  
  A `null` value means the user group has no recorded creator, which is often
  because the user group is very old, or because it was created via a data
  import tool or [management command][management-commands].
  
  **Changes**: New in Zulip 10.0 (feature level 292).
  [management-commands]: https://zulip.readthedocs.io/en/latest/production/management-commands.html
  

- `description` (optional)
  Type: string
  
  The description of the user group.
  

- `members` (optional)
  Type: Array<integer>
  
  Array containing the ID of the users who are
  members of this user group.
  
  **Changes**: Prior to Zulip 10.0 (feature level 303), this
  list also included deactivated users who were members of
  the user group before being deactivated.
  
  
  Items:
    Type: integer

- `direct_subgroup_ids` (optional)
  Type: Array<integer>
  
  Array containing the ID of the direct_subgroups of
  this user group.
  
  **Changes**: New in Zulip 6.0 (feature level 131).
  Introduced in feature level 127 as `subgroups`, but
  clients can ignore older events as this feature level
  predates subgroups being fully implemented.
  
  
  Items:
    Type: integer

- `id` (optional)
  Type: integer
  
  The ID of the user group.
  

- `is_system_group` (optional)
  Type: boolean
  
  Whether the user group is a system group which cannot be
  directly modified by users.
  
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