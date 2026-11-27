# RealmAuthenticationMethod

Type: RealmAuthenticationMethod

Dictionary describing the properties of an authentication method for the
organization - its enabled status and availability for use by the
organization.


Schema: [RealmAuthenticationMethod](/api/models/realmauthenticationmethod.md)

- `enabled` (optional)
  Type: boolean
  
  Boolean describing whether the authentication method (i.e. its key)
  is enabled in this organization.
  

- `available` (optional)
  Type: boolean
  
  Boolean describing whether the authentication method is available for use.
  If false, the organization is not eligible to enable the authentication
  method.
  

- `unavailable_reason` (optional)
  Type: string
  
  Reason why the authentication method is unavailable. This field is optional
  and is only present when 'available' is false.
  

Additional properties: false