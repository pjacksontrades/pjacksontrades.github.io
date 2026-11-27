# Deactivate an organization

`POST /realm/deactivate`

[Deactivate an organization](/help/deactivate-your-organization) on the
Zulip server. Deactivating an organization immediately logs out all of
its users and prevents them from logging in again.

A deactivated organization can be reactivated via a [management
command](https://zulip.readthedocs.io/en/latest/production/management-commands.html),
unless its data has been permanently deleted (see the
[`deletion_delay_days` parameter](/api/deactivate-realm#parameter-deletion_delay_days)
below).

This endpoint is primarily useful for Zulip servers that host
[multiple organizations](https://zulip.readthedocs.io/en/latest/production/multiple-organizations.html).


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Request body: application/x-www-form-urlencoded

Type: object

- `deletion_delay_days` (optional)
  Type: integer; nullable
  
  The number of days to wait before permanently deleting all
  of the deactivated organization's data (users, channels,
  messages, etc.).
  
  A value of `0` will delete the organization's data
  immediately, which means that the organization cannot be
  reactivated. A `null` value indicates that the organization's
  data will not be deleted, but rather retained indefinitely.
  
  Valid values for this parameter are limited to the range
  permitted by the server, indicated by the
  `server_min_deactivated_realm_deletion_days` and
  `server_max_deactivated_realm_deletion_days` fields in the
  [`POST /register`](/api/register-queue) response. A value of
  `null` is only permitted when
  `server_max_deactivated_realm_deletion_days` is `null`. A
  value of `0` is only permitted when
  `server_min_deactivated_realm_deletion_days` is `null`.
  
  These limits do not apply to
  [Zulip Cloud demo organizations](/help/demo-organizations),
  for which this parameter is instead required: it must be `0`
  when the organization owner has not configured an email
  address, and otherwise must not exceed the number of days
  remaining before the demo organization's scheduled deletion.
  
  **Changes**: New in Zulip 10.0 (feature level 332).
  
  
  Example:
  
  ```json
  30
  ```

Additional properties: false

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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when the current user is
    not an organization owner:
    
    
    Example:
    
    ```json
    {
      "code": "UNAUTHORIZED_PRINCIPAL",
      "msg": "Must be an organization owner",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when `deletion_delay_days`
    is below the minimum permitted by the server:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Data deletion time must be at least 14 days in the future.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when `deletion_delay_days`
    exceeds the maximum permitted by the server:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Data deletion time must be at most 30 days in the future.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    An example JSON response for when an invalid
    `deletion_delay_days` is given for a
    [Zulip Cloud demo organization](/help/demo-organizations):
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Invalid data deletion time for demo organization.",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/realm/deactivate' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'deletion_delay_days=30'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/deactivate', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'deletion_delay_days=30',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/realm/deactivate',
    data='deletion_delay_days=30'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
