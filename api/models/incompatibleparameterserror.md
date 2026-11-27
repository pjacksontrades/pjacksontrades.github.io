# IncompatibleParametersError

Type: JsonResponseBase & any & any

Schema: [IncompatibleParametersError](/api/models/incompatibleparameterserror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  ### Incompatible request parameters
  
  A typical failed JSON response for when two or more, optional
  parameters are supplied that are incompatible with each other.
  
  The value of `parameters` in the response is string containing
  the parameters, separated by commas, that are incompatible.
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Unsupported parameter combination: object_id, object_name",
    "result": "error",
    "parameters": "object_id, object_name"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `parameters` (optional)
    Type: string
    
    A string containing the parameters, separated by commas,
    that are incompatible.
    
  
  Additional properties: false