# Add a navigation view

`POST /navigation_views`

Adds a new custom left sidebar navigation view configuration
for the current user.

This can be used both to configure built-in navigation views,
or to add new navigation views.

**Changes**: New in Zulip 11.0 (feature level 390).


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

Type: NavigationView

Represents a user's personal configuration for a specific
navigation view (displayed most visibly at the top of the web
application's left sidebar).

Navigation views can be either an override to the default
behavior of a built-in view, or a custom view.

**Changes**: New in Zulip 11.0 (feature level 390).


Schema: [NavigationView](/api/models/navigationview.md)

- `fragment` (required)
  Type: string
  
  A unique identifier for the view, used to determine navigation
  behavior when clicked.
  
  Clients should use this value to navigate to the corresponding URL hash.
  
  
  Example:
  
  ```json
  "narrow/is/alerted"
  ```

- `is_pinned` (required)
  Type: boolean
  
  Determines whether the view appears directly in the sidebar or
  is hidden in the "More Views" menu.
  
  - `true` - Pinned and visible in the sidebar.
  - `false` - Hidden and accessible via the "More Views" menu.
  
  
  Example:
  
  ```json
  true
  ```

- `name` (optional)
  Type: string; nullable
  
  The user-facing name for custom navigation views. Omit this
  field for built-in views.
  
  
  Example:
  
  ```json
  "Alert Words"
  ```

Additional properties: false

Responses:

- 200: Request succeeded.

Content type: application/json

Type: JsonResponseBase & any & object

allOf:
  Reference: [JsonSuccessBase](/api/models/jsonsuccessbase.md); Type: JsonResponseBase & any
  
  **Changes**: As of Zulip 7.0 (feature level 167), if any
  parameters sent in the request are not supported by this
  endpoint, a successful JSON response will include an
  [`ignored_parameters_unsupported`][ignored_params] array.
  
  A typical successful JSON response may look like:
  
  [ignored_params]: /api/rest-error-handling#ignored-parameters
  

  Type: object
  
  Example:
  
  ```json
  {
    "result": "success",
    "msg": ""
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [CodedError](/api/models/codederror.md)

allOf:
  Reference: [CodedErrorBase](/api/models/codederrorbase.md); Type: JsonResponseBase & any

  Type: any
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `code` (optional)
    Type: any
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/navigation_views' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'fragment=narrow%2Fis%2Falerted&is_pinned=true&name=Alert%20Words'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/navigation_views', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'fragment=narrow%2Fis%2Falerted&is_pinned=true&name=Alert%20Words',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/navigation_views',
    data='fragment=narrow%2Fis%2Falerted&is_pinned=true&name=Alert%20Words'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
