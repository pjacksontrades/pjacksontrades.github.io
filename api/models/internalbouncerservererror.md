# InternalBouncerServerError

Type: JsonResponseBase & any & any & any

Schema: [InternalBouncerServerError](/api/models/internalbouncerservererror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ## Internal bouncer server error
  
  A typical failed JSON response for when a 5xx error occurs on the bouncer server.
  
  
  Example:
  
  ```json
  {
    "code": "INTERNAL_SERVER_ERROR_ON_BOUNCER",
    "msg": "Internal server error on Zulip push notification service, retry later.",
    "result": "error"
  }
  ```