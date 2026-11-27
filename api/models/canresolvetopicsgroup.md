# CanResolveTopicsGroup

Type: integer | object & any

Schema: [CanResolveTopicsGroup](/api/models/canresolvetopicsgroup.md)

allOf:
  Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

  Type: any
  
  A [group-setting value][setting-values] defining the set of users
  who have permission to resolve topics in the channel.
  
  Users who have similar realm-level permissions can resolve topics
  in a channel regardless of the value of this setting.
  
  **Changes**: New in Zulip 11.0 (feature level 402).
  
  [setting-values]: /api/group-setting-values
  