# GroupSettingValue

Type: integer | object

Schema: [GroupSettingValue](/api/models/groupsettingvalue.md)

oneOf:
  Type: integer
  
  The ID of the [user group](/help/user-groups) with this permission.
  

  Type: object
  
  An object with these fields:
  
  
  - `direct_members` (optional)
    Type: Array<integer>
    
    The list of IDs of individual users in the collection of users with this permission.
    
    **Changes**: Prior to Zulip 10.0 (feature level 303), this list would include
    deactivated users who had the permission before being deactivated.
    
    
    Items:
      Type: integer
  
  - `direct_subgroups` (optional)
    Type: Array<integer>
    
    The list of IDs of the groups in the collection of users with this permission.
    
    
    Items:
      Type: integer
  
  Additional properties: false