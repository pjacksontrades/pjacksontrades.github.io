# InvalidApiKeyError

Type: JsonResponseBase & any & any & any

Schema: [InvalidApiKeyError](/api/models/invalidapikeyerror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ### Invalid API key
  
  A typical failed JSON response for when the API key is invalid.
  
  
  Example:
  
  ```json
  {
    "code": "INVALID_API_KEY",
    "msg": "Invalid API key",
    "result": "error"
  }
  ```