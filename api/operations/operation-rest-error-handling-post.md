# Error handling

`POST /rest-error-handling`

Common error to many endpoints


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Responses:

- 400: Bad request.


Content type: application/json

Type: JsonResponseBase & any & any & any | JsonResponseBase & any & any

oneOf:
  Reference: [InvalidApiKeyError](/api/models/invalidapikeyerror.md); Type: JsonResponseBase & any & any & any

  Reference: [MissingArgumentError](/api/models/missingargumenterror.md); Type: JsonResponseBase & any & any

  Reference: [IncompatibleParametersError](/api/models/incompatibleparameterserror.md); Type: JsonResponseBase & any & any

  Reference: [UserNotAuthorizedError](/api/models/usernotauthorizederror.md); Type: JsonResponseBase & any & any & any

- 401: Unauthorized.


Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Reference: [UserDeactivatedError](/api/models/userdeactivatederror.md); Type: JsonResponseBase & any & any & any

  Reference: [RealmDeactivatedError](/api/models/realmdeactivatederror.md); Type: JsonResponseBase & any & any & any

- 429: Rate limit exceeded.


Content type: application/json

Type: JsonResponseBase & any & any

oneOf:
  Reference: [RateLimitedError](/api/models/ratelimitederror.md); Type: JsonResponseBase & any & any

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/rest-error-handling'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/rest-error-handling', {
  method: 'POST',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post('https://example.zulipchat.com/api/v1/rest-error-handling')
print(response.text)
```
