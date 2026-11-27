# CodedErrorBase

Type: JsonResponseBase & any

Schema: [CodedErrorBase](/api/models/codederrorbase.md)

allOf:
  Reference: [JsonResponseBase](/api/models/jsonresponsebase.md); Type: JsonResponseBase

  Type: any
  
  - `result` (required)
    Type: any
    
    enum: ["error"]
  
  - `msg` (required)
    Type: string
  
  - `code` (required)
    Type: string
    
    A string that identifies the error.
    