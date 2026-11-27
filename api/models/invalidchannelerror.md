# InvalidChannelError

Type: JsonResponseBase & any & any

Schema: [InvalidChannelError](/api/models/invalidchannelerror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  Example:
  
  ```json
  {
    "msg": "Invalid channel ID",
    "code": "BAD_REQUEST",
    "result": "error"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  Additional properties: false