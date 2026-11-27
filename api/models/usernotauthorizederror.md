# UserNotAuthorizedError

Type: JsonResponseBase & any & any & any

Schema: [UserNotAuthorizedError](/api/models/usernotauthorizederror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ### User not authorized for query
  
  A typical failed JSON response for when the user is not authorized for
  a query.
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "User not authorized for this query",
    "result": "error"
  }
  ```