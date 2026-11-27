# Add alert words

`POST /users/me/alert_words`

Add words (or phrases) to the user's set of configured [alert words][alert-words].

[alert-words]: /help/dm-mention-alert-notifications#alert-words


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Request body: application/x-www-form-urlencoded (required)

Type: object

- `alert_words` (required)
  Type: Array<string>
  
  An array of strings to be added to the user's set of configured
  alert words. Strings already present in the user's set of alert words
  already are ignored.
  
  Alert words are case insensitive.
  
  
  Example:
  
  ```json
  [
    "foo",
    "bar"
  ]
  ```
  
  Items:
    Type: string

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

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
    "result": "success",
    "msg": "",
    "alert_words": [
      "foo",
      "bar",
      "natural",
      "illustrious"
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `alert_words` (optional)
    Type: Array<string>
    
    An array of strings, where each string is an alert word (or phrase)
    configured by the user.
    
    
    Items:
      Type: string
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON response for when a supplied alert word (or phrase)
  exceeds the character limit:
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "alert_words[0] is too long (limit: 100 characters)",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/users/me/alert_words' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'alert_words=foo&alert_words=bar'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/users/me/alert_words', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'alert_words=foo&alert_words=bar',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/users/me/alert_words',
    data='alert_words=foo&alert_words=bar'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
