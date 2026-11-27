# FailedToConnectBouncerError

Type: JsonResponseBase & any & any & any

Schema: [FailedToConnectBouncerError](/api/models/failedtoconnectbouncererror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ## Failed to connect bouncer
  
  A typical failed JSON response for when a network error occurs
  while the server attempts to connect to the bouncer server.
  
  
  Example:
  
  ```json
  {
    "code": "FAILED_TO_CONNECT_BOUNCER",
    "msg": "Network error while connecting to Zulip push notification service.",
    "result": "error"
  }
  ```