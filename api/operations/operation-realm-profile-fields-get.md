# Get all custom profile fields

`GET /realm/profile_fields`

Get all the [custom profile fields](/help/custom-profile-fields)
configured for the user's organization.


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
    "custom_fields": [
      {
        "id": 1,
        "name": "Phone number",
        "type": 1,
        "hint": "",
        "field_data": "",
        "order": 1,
        "required": true,
        "editable_by_user": false
      },
      {
        "id": 2,
        "name": "Biography",
        "type": 2,
        "hint": "What are you known for?",
        "field_data": "",
        "order": 2,
        "required": true,
        "editable_by_user": true
      },
      {
        "id": 3,
        "name": "Favorite food",
        "type": 1,
        "hint": "Or drink, if you'd prefer",
        "field_data": "",
        "order": 3,
        "required": false,
        "editable_by_user": true
      },
      {
        "id": 4,
        "name": "Favorite editor",
        "type": 3,
        "hint": "",
        "field_data": "{\"0\":{\"text\":\"Vim\",\"order\":\"1\"},\"1\":{\"text\":\"Emacs\",\"order\":\"2\"}}",
        "order": 4,
        "display_in_profile_summary": true,
        "required": true,
        "editable_by_user": true
      },
      {
        "id": 5,
        "name": "Birthday",
        "type": 4,
        "hint": "",
        "field_data": "",
        "order": 5,
        "required": false,
        "editable_by_user": false
      },
      {
        "id": 6,
        "name": "Favorite website",
        "type": 5,
        "hint": "Or your personal blog's URL",
        "field_data": "",
        "order": 6,
        "display_in_profile_summary": true,
        "required": false,
        "editable_by_user": true
      },
      {
        "id": 7,
        "name": "Mentor",
        "type": 6,
        "hint": "",
        "field_data": "",
        "order": 7,
        "required": true,
        "editable_by_user": false
      },
      {
        "id": 8,
        "name": "GitHub",
        "type": 7,
        "hint": "Enter your GitHub username",
        "field_data": "{\"subtype\":\"github\"}",
        "order": 8,
        "required": true,
        "editable_by_user": true,
        "use_for_user_matching": true
      },
      {
        "id": 9,
        "name": "Pronouns",
        "type": 8,
        "hint": "What pronouns should people use to refer to you?",
        "order": 9,
        "required": false,
        "editable_by_user": true
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `custom_fields` (optional)
    Type: Array<CustomProfileField>
    
    An array containing all the custom profile fields defined in this
    Zulip organization.
    
    
    Items:
      Reference: [CustomProfileField](/api/models/customprofilefield.md); Type: CustomProfileField
      
      Dictionary containing the details of a custom profile field configured
      for this organization.
      
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/realm/profile_fields'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/profile_fields', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/realm/profile_fields')
print(response.text)
```
