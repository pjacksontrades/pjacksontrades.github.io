# ApiKeyResponse

Type: JsonResponseBase & any & any

Schema: [ApiKeyResponse](/api/models/apikeyresponse.md)

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: any
  
  Example:
  
  ```json
  {
    "api_key": "gjA04ZYcqXKalvYMA8OeXSfzUOLrtbZv",
    "email": "iago@zulip.com",
    "msg": "",
    "result": "success",
    "user_id": 5
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `api_key` (required)
    Type: string
    
    The API key that can be used to authenticate as the requested user.
    
  
  - `email` (required)
    Type: string
    
    The email address of the user who owns the API key.
    
  
  - `user_id` (optional)
    Type: integer
    
    The unique ID of the user who owns the API key.
    
    **Changes**: New in Zulip 7.0 (feature level 171).
    
  
  Additional properties: false