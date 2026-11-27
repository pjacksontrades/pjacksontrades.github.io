# InvitationFailedError

Type: JsonResponseBase & any & any

Schema: [InvitationFailedError](/api/models/invitationfailederror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `errors` (optional)
    Type: Array<Array<string | boolean>>
    
    An array of arrays of length 3, where each inner array consists of (a) an email
    address that was skipped while sending invitations, (b) the corresponding error
    message, and (c) a boolean which is `true` when the email address already uses Zulip
    and the corresponding user is deactivated in the organization.
    
    
    Items:
      Type: Array<string | boolean>
      
      Items:
        Type: string | boolean
        
        oneOf:
          Type: string
        
          Type: boolean
  
  - `sent_invitations` (optional)
    Type: boolean
    
    A boolean specifying whether any invitations were sent.
    
  
  - `daily_limit_reached` (optional)
    Type: boolean
    
    A boolean specifying whether the limit on the number of invitations that can
    be sent in the organization in a day has been reached.
    
  
  - `license_limit_reached` (optional)
    Type: boolean
    
    A boolean specifying whether the organization have enough unused Zulip licenses
    to invite specified number of users.
    
  
  Additional properties: false