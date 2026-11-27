# Add a code playground

`POST /realm/playgrounds`

Configure [code playgrounds](/help/code-blocks#code-playgrounds) for the organization.

**Changes**: New in Zulip 4.0 (feature level 49). A parameter encoding bug was
fixed in Zulip 4.0 (feature level 57).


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

- `name` (required)
  Type: string
  
  The user-visible display name of the playground which can be
  used to pick the target playground, especially when multiple
  playground options exist for that programming language.
  
  
  Example:
  
  ```json
  "Python playground"
  ```

- `pygments_language` (required)
  Type: string
  
  The name of the Pygments language lexer for that
  programming language.
  
  
  Example:
  
  ```json
  "Python"
  ```

- `url_template` (required)
  Type: string
  
  The [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570.html)
  compliant URL template for the playground. The template should
  contain exactly one variable named `code`, which determines how the
  extracted code should be substituted in the playground URL.
  
  **Changes**: New in Zulip 8.0 (feature level 196). This replaced the
  `url_prefix` parameter, which was used to construct URLs by just
  concatenating `url_prefix` and `code`.
  
  
  Example:
  
  ```json
  "https://python.example.com?code={code}"
  ```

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
    "id": 1,
    "result": "success",
    "msg": ""
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `id` (optional)
    Type: integer
    
    The numeric ID assigned to this playground.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/realm/playgrounds' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=Python%20playground&pygments_language=Python&url_template=https%3A%2F%2Fpython.example.com%3Fcode%3D%7Bcode%7D'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/playgrounds', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=Python%20playground&pygments_language=Python&url_template=https%3A%2F%2Fpython.example.com%3Fcode%3D%7Bcode%7D',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/realm/playgrounds',
    data='name=Python%20playground&pygments_language=Python&url_template=https%3A%2F%2Fpython.example.com%3Fcode%3D%7Bcode%7D'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
