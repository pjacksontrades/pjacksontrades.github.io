# Get data export consent state

`GET /export/realm/consents`

Fetches which users have [consented](/help/export-your-organization#configure-whether-administrators-can-export-your-private-data)
for their private data to be exported by organization administrators.

**Changes**: Changes in Zulip 12.0 (feature level 430). Added an
integer field `email_address_visibility` to the objects in the
`export_consents` array.

New in Zulip 10.0 (feature level 295).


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
    "export_consents": [
      {
        "user_id": 11,
        "consented": true,
        "email_address_visibility": 1
      },
      {
        "user_id": 6,
        "consented": false,
        "email_address_visibility": 2
      }
    ],
    "msg": "",
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `export_consents` (optional)
    Type: Array<object>
    
    An array of objects where each object contains a user ID, whether the
    user has consented for their private data to be exported, and their
    email visibility policy.
    
    
    Items:
      Type: object
      
      - `user_id` (optional)
        Type: integer
        
        The user ID.
        
      
      - `consented` (optional)
        Type: boolean
        
        Whether the user has consented for their private data export.
        
      
      - `email_address_visibility` (optional)
        Reference: [EmailAddressVisibility](/api/models/emailaddressvisibility.md); Type: EmailAddressVisibility
        
        The [policy][permission-level] for [which other users][help-email-visibility]
        in this organization can see the user's real email address.
        
        - 1 = Everyone
        - 2 = Members only
        - 3 = Administrators only
        - 4 = Nobody
        - 5 = Moderators only
        
        **Changes**: New in Zulip 7.0 (feature level 163), replacing the
        realm-level setting.
        
        [permission-level]: /api/roles-and-permissions#permission-levels
        [help-email-visibility]: /help/configure-email-visibility
        
      
      Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/export/realm/consents'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/export/realm/consents', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/export/realm/consents')
print(response.text)
```
