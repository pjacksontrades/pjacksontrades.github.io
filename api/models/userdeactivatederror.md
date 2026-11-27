# UserDeactivatedError

Type: JsonResponseBase & any & any & any

Schema: [UserDeactivatedError](/api/models/userdeactivatederror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ### User account deactivated
  
  A typical failed json response for when user's account is deactivated.
  
  **Changes**: As of Zulip 5.0 (feature level 76), these errors use the
  HTTP 401 status code. Before this feature level, they used the HTTP 403
  status code.
  
  
  Example:
  
  ```json
  {
    "code": "USER_DEACTIVATED",
    "msg": "Account is deactivated",
    "result": "error"
  }
  ```