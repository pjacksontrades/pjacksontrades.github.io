# IgnoredParametersBase

Type: JsonResponseBase & any

Schema: [IgnoredParametersBase](/api/models/ignoredparametersbase.md)

allOf:
  Reference: [JsonResponseBase](/api/models/jsonresponsebase.md); Type: JsonResponseBase

  Type: any
  
  - `result` (required)
    Type: any
    
    enum: ["success"]
  
  - `msg` (required)
    Type: string
  
  - `ignored_parameters_unsupported` (optional)
    Reference: [IgnoredParametersUnsupported](/api/models/ignoredparametersunsupported.md); Type: Array<string>
    
    An array of any parameters sent in the request that are not
    supported by the endpoint.
    
    See [error handling](/api/rest-error-handling#ignored-parameters) documentation
    for details on this and its change history.
    