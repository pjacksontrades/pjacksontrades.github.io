# NoActivePushDeviceError

Type: JsonResponseBase & any & any & any

Schema: [NoActivePushDeviceError](/api/models/noactivepushdeviceerror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ## No active push device
  
  A typical failed JSON response for when no registered device is available
  for the user (and `push_account_id`) to receive a push notification.
  
  
  Example:
  
  ```json
  {
    "code": "NO_ACTIVE_PUSH_DEVICE",
    "msg": "No active registered push device",
    "result": "error"
  }
  ```