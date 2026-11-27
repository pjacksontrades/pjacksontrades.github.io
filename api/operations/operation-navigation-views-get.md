# Get all navigation views

`GET /navigation_views`

Fetch all configured custom navigation views for the current user.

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
    "navigation_views": [
      {
        "fragment": "narrow/is/alerted",
        "is_pinned": false,
        "name": "Alert Words"
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `navigation_views` (optional)
    Type: Array<NavigationView>
    
    An array of dictionaries containing the user's navigation views.
    
    
    Items:
      Reference: [NavigationView](/api/models/navigationview.md); Type: NavigationView
      
      Represents a user's personal configuration for a specific
      navigation view (displayed most visibly at the top of the web
      application's left sidebar).
      
      Navigation views can be either an override to the default
      behavior of a built-in view, or a custom view.
      
      **Changes**: New in Zulip 11.0 (feature level 390).
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/navigation_views'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/navigation_views', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/navigation_views')
print(response.text)
```
