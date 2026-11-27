# InvalidMessageError

Type: JsonResponseBase & any & any

Schema: [InvalidMessageError](/api/models/invalidmessageerror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  Example:
  
  ```json
  {
    "msg": "Invalid message(s)",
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