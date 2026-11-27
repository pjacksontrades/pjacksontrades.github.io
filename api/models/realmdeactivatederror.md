# RealmDeactivatedError

Type: JsonResponseBase & any & any & any

Schema: [RealmDeactivatedError](/api/models/realmdeactivatederror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ### Realm deactivated
  
  A typical failed json response for when user's organization is deactivated.
  
  **Changes**: As of Zulip 5.0 (feature level 76), these errors use the
  HTTP 401 status code. Before this feature level, they used the HTTP 403
  status code.
  
  
  Example:
  
  ```json
  {
    "code": "REALM_DEACTIVATED",
    "msg": "This organization is deactivated",
    "result": "error"
  }
  ```