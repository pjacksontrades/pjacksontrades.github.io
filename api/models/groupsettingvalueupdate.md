# GroupSettingValueUpdate

Type: GroupSettingValueUpdate

Schema: [GroupSettingValueUpdate](/api/models/groupsettingvalueupdate.md)

- `new` (required)
  Type: any & integer | object
  
  allOf:
    Type: any
    
    The new [group-setting value](/api/group-setting-values) for who would
    have this permission.
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

- `old` (optional)
  Type: any & integer | object
  
  allOf:
    Type: any
    
    The expected current [group-setting value](/api/group-setting-values)
    for who has this permission.
    
  
    Reference: [GroupSettingValue](/api/models/groupsettingvalue.md); Type: integer | object

Additional properties: false