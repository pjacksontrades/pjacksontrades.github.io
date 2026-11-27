# RateLimitedError

Type: JsonResponseBase & any & any

Schema: [RateLimitedError](/api/models/ratelimitederror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  ### Rate limit exceeded
  
  A typical failed JSON response for when a rate limit is exceeded.
  Zulip sets a few [HTTP response headers][rate-limit-headers]
  to help with preventing rate limit errors.
  
  The value of `retry-after` in the response indicates how many
  seconds the client must wait before making additional requests.
  
  **Changes**: Before Zulip 4.0 (feature level 36), the `code` key
  was not present in rate limit errors.
  
  [rate-limit-headers]: /api/http-headers#rate-limiting-response-headers
  
  
  Example:
  
  ```json
  {
    "code": "RATE_LIMIT_HIT",
    "msg": "API usage exceeded rate limit",
    "result": "error",
    "retry-after": 28.706807374954224
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  - `retry-after` (optional)
    Type: integer
    
    How many seconds the client must wait before making
    additional requests.
    
  
  Additional properties: false