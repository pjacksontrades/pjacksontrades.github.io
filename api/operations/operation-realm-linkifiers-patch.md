# Reorder linkifiers

`PATCH /realm/linkifiers`

Change the order that the regular expression patterns in the organization's
[linkifiers](/help/add-a-custom-linkifier) are matched in messages and topics.
Useful when defining linkifiers with overlapping patterns.

**Changes**: New in Zulip 8.0 (feature level 202). Before this feature level,
linkifiers were always processed in order by ID, which meant users would
need to delete and recreate them to reorder the list of linkifiers.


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

- `ordered_linkifier_ids` (required)
  Type: Array<integer>
  
  A list of the IDs of all the linkifiers defined in this
  organization, in the desired new order.
  
  
  Example:
  
  ```json
  [
    3,
    2,
    1,
    5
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
curl -X PATCH 'https://example.zulipchat.com/api/v1/realm/linkifiers' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'ordered_linkifier_ids=3&ordered_linkifier_ids=2&ordered_linkifier_ids=1&ordered_linkifier_ids=5'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/linkifiers', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'ordered_linkifier_ids=3&ordered_linkifier_ids=2&ordered_linkifier_ids=1&ordered_linkifier_ids=5',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/realm/linkifiers',
    data='ordered_linkifier_ids=3&ordered_linkifier_ids=2&ordered_linkifier_ids=1&ordered_linkifier_ids=5'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
