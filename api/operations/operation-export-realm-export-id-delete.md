# Delete a data export

`DELETE /export/realm/{export_id}`

Delete a completed public or standard [data export][export-data]
of the organization.

Data exports that happened on a previous server (i.e., an export
with `"export_from_prior_server": true` in the
[`GET /export/realm`](/api/get-realm-exports#response) response)
cannot be deleted using this endpoint, since their tarball is no
longer stored on this server; attempting to do so fails with
the same error as for an export that has already been deleted.

This endpoint's success response does not describe the resulting
state of the organization's data exports. Clients should rely
on the [`realm_export` event](/api/get-events#realm_export),
which every organization administrator receives whenever a
data export's state changes, for the current state of an
organization's data exports.

**Changes**: Prior to Zulip 13.0 (feature level 506), data
exports without a tarball stored on this server had no
dedicated status, so attempting to delete one resulted in an
unexpected error. Starting at that feature level, such a
delete attempt instead fails cleanly, as described above. This
change was also backported to the Zulip 12.x series, at
feature level 499.

New in Zulip 2.1.

[export-data]: /help/export-your-organization#export-data-in-an-importable-format


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Parameters:

- `export_id` (path, integer, required) - The ID of the data export to be deleted.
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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  A typical failed JSON response for an invalid data export ID.
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Invalid data export ID",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X DELETE 'https://example.zulipchat.com/api/v1/export/realm/1'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/export/realm/1', {
  method: 'DELETE',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.delete('https://example.zulipchat.com/api/v1/export/realm/1')
print(response.text)
```
