# NonExistingChannelIdError

Type: JsonResponseBase & any & any

Schema: [NonExistingChannelIdError](/api/models/nonexistingchanneliderror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  Example:
  
  ```json
  {
    "code": "STREAM_DOES_NOT_EXIST",
    "msg": "Channel with ID '9' does not exist",
    "result": "error",
    "stream_id": 9
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `stream_id` (optional)
    Type: integer
    
    The channel ID that could not be found.
    
  
  Additional properties: false