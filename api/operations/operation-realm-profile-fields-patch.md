# Reorder custom profile fields

`PATCH /realm/profile_fields`

Reorder the custom profile fields in the user's organization.

Custom profile fields are displayed in Zulip UI widgets in order; this
endpoint allows administrative settings UI to change the field ordering.

This endpoint is used to implement the dragging feature described in the
[custom profile fields documentation](/help/custom-profile-fields).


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

- `order` (required)
  Type: Array<integer>
  
  A list of the IDs of all the custom profile fields defined in this
  organization, in the desired new order.
  
  
  Example:
  
  ```json
  [
    11,
    10,
    9,
    8,
    7,
    6,
    5,
    4,
    3,
    2,
    1
  ]
  ```
  
  Items:
    Type: integer

Responses:

- 200: Success.

Content type: application/json

Type: JsonResponseBase & any & any

Schema: [JsonSuccess](/api/models/jsonsuccess.md)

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
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/realm/profile_fields' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'order=11&order=10&order=9&order=8&order=7&order=6&order=5&order=4&order=3&order=2&order=1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/profile_fields', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'order=11&order=10&order=9&order=8&order=7&order=6&order=5&order=4&order=3&order=2&order=1',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/realm/profile_fields',
    data='order=11&order=10&order=9&order=8&order=7&order=6&order=5&order=4&order=3&order=2&order=1'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
