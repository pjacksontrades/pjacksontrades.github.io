# MissingArgumentError

Type: JsonResponseBase & any & any

Schema: [MissingArgumentError](/api/models/missingargumenterror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  ### Missing request parameter
  
  A typical failed JSON response for when a required request parameter
  is not supplied.
  
  The value of `var_name` contains information about the missing parameter.
  
  
  Example:
  
  ```json
  {
    "code": "REQUEST_VARIABLE_MISSING",
    "msg": "Missing 'content' argument",
    "result": "error",
    "var_name": "content"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `var_name` (optional)
    Type: string
    
    It contains the information about the missing parameter.
    
  
  Additional properties: false