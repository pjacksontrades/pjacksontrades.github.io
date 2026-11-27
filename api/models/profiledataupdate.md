# ProfileDataUpdate

Type: ProfileDataUpdate

Schema: [ProfileDataUpdate](/api/models/profiledataupdate.md)

- `id` (required)
  Type: integer
  
  The ID of the custom profile field to update.
  

- `value` (required)
  Type: string | Array<integer>
  
  The new value for the user of the specified custom profile field.
  
  If null, then any value already set for the specified custom
  profile field will be removed.
  
  
  oneOf:
    Type: string; nullable
    
    A string value that matches the [type of the custom profile
    field](/help/custom-profile-fields#profile-field-types), e.g., if the
    profile field type is a link then the string must be a URL.
    
  
    Type: Array<integer>
    
    An array of integer user IDs, which is for the **Users** type of
    [custom profile field](/help/custom-profile-fields#profile-field-types).
    
    
    Items:
      Type: integer

Additional properties: false