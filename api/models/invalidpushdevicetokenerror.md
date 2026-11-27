# InvalidPushDeviceTokenError

Type: JsonResponseBase & any & any & any

Schema: [InvalidPushDeviceTokenError](/api/models/invalidpushdevicetokenerror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ## Invalid push device token
  
  A typical failed JSON response for when the push device token is not
  recognized by the Zulip server:
  
  
  Example:
  
  ```json
  {
    "code": "INVALID_PUSH_DEVICE_TOKEN",
    "msg": "Device not recognized",
    "result": "error"
  }
  ```