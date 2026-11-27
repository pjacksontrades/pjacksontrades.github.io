# User

Type: UserBase & any

Schema: [User](/api/models/user.md)

allOf:
  Reference: [UserBase](/api/models/userbase.md); Type: UserBase
  
  A dictionary containing basic data on a given Zulip user.
  
  **Changes**: Removed `is_billing_admin` field in Zulip 10.0 (feature level 363), as it was
  replaced by the `can_manage_billing_group` realm setting.
  

  Type: any
  
  - `user_id` (optional)
    Type: any
  
  - `delivery_email` (optional)
    Type: any; nullable
  
  - `email` (optional)
    Type: any
  
  - `full_name` (optional)
    Type: any
  
  - `date_joined` (optional)
    Type: any
  
  - `is_active` (optional)
    Type: any
  
  - `is_owner` (optional)
    Type: any
  
  - `is_admin` (optional)
    Type: any
  
  - `is_guest` (optional)
    Type: any
  
  - `is_bot` (optional)
    Type: any
  
  - `bot_type` (optional)
    Type: any; nullable
  
  - `bot_owner_id` (optional)
    Type: any; nullable
  
  - `role` (optional)
    Type: any
  
  - `timezone` (optional)
    Type: any
  
  - `avatar_url` (optional)
    Type: any; nullable
  
  - `avatar_version` (optional)
    Type: any
  
  - `is_imported_stub` (optional)
    Type: any
  
  - `is_deleted` (optional)
    Type: any
  
  - `profile_data` (optional)
    Reference: [ProfileData](/api/models/profiledata.md); Type: ProfileData
    
    Only present if `is_bot` is false; bots can't have custom profile fields.
    
    A dictionary containing custom profile field data for the user. Each entry
    maps the integer ID of a custom profile field in the organization to a
    dictionary containing the user's data for that field. Generally the data
    includes just a single `value` key; for those custom profile fields
    supporting Markdown, a `rendered_value` key will also be present.
    
  
  Additional properties: false