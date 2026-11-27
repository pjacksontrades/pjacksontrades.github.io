# NonExistingChannelNameError

Type: JsonResponseBase & any & any

Schema: [NonExistingChannelNameError](/api/models/nonexistingchannelnameerror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  Example:
  
  ```json
  {
    "code": "STREAM_DOES_NOT_EXIST",
    "msg": "Channel 'nonexistent' does not exist",
    "result": "error",
    "stream": "nonexistent"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `stream` (optional)
    Type: string
    
    The name of the channel that could not be found.
    
  
  Additional properties: false