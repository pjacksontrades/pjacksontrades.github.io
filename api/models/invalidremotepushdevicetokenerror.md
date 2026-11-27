# InvalidRemotePushDeviceTokenError

Type: JsonResponseBase & any & any & any

Schema: [InvalidRemotePushDeviceTokenError](/api/models/invalidremotepushdevicetokenerror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ## Invalid push device token
  
  A typical failed JSON response for when the push device token is not recognized
  by the push notification bouncer:
  
  
  Example:
  
  ```json
  {
    "code": "INVALID_REMOTE_PUSH_DEVICE_TOKEN",
    "msg": "Device not recognized by the push bouncer",
    "result": "error"
  }
  ```