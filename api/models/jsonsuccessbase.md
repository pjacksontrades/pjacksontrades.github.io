# JsonSuccessBase

Type: JsonResponseBase & any

**Changes**: As of Zulip 7.0 (feature level 167), if any
parameters sent in the request are not supported by this
endpoint, a successful JSON response will include an
[`ignored_parameters_unsupported`][ignored_params] array.

A typical successful JSON response may look like:

[ignored_params]: /api/rest-error-handling#ignored-parameters


Schema: [JsonSuccessBase](/api/models/jsonsuccessbase.md)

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
    