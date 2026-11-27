# Create a data export

`POST /export/realm`

!!! warn ""

    **Note**: If you're the administrator of a self-hosted installation,
    you may be looking for the documentation on [server data export and
    import][data-export] or [server backups][backups].

Create a public or a standard [data export][export-data] of the
organization.

This endpoint only queues the data export; it does not wait for
the export to complete, which depending on the size of the
organization can take anywhere from seconds to an hour.
Therefore, this endpoint's success response does not describe
the outcome of the export.

To find out the outcome of the export, clients should rely on the
[`realm_export` event](/api/get-events#realm_export), which is
which is sent to every organization administrator immediately
when the export is requested, and again once it completes or
fails. Additionally, when the export succeeds, the user who
requested it will receive a direct message from the Notification
Bot with a link to the organization's data exports panel, where
the export can be downloaded.

**Changes**: Prior to Zulip 10.0 (feature level 304), only public
data exports could be created using this endpoint.

New in Zulip 2.1.

[export-data]: /help/export-your-organization#export-data-in-an-importable-format
[data-export]: https://zulip.readthedocs.io/en/stable/production/export-and-import.html#data-export
[backups]: https://zulip.readthedocs.io/en/stable/production/export-and-import.html#backups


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

- `export_type` (optional)
  Type: string
  
  Whether the data export should be public, full with consent,
  or full without consent.
  
  - `public` = Public data only export.
  - `full_with_consent` = Public and private data export (with consent), which includes
    private data for users who have granted consent.
  - `full_without_consent` = All public and private data export, which includes private data for
    all users. This option requires the organization to have
    the `owner_full_content_access` feature enabled.
  
  If not specified, defaults to `public`.
  
  **Changes**: Zulip 12.0 (feature level 449) changed the type of
  this field from int to string with `1` being replaced by `public` and
  `2` being replaced by `full_with_consent`. The option `full_without_consent`
  was added for full exports without member consent.
  
  New in Zulip 10.0 (feature level 304). Previously,
  all export requests were public data exports.
  
  
  default: "public"
  
  enum: ["public","full_with_consent","full_without_consent"]
  
  Example:
  
  ```json
  "full_with_consent"
  ```

Responses:

- 200: Success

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
    
    The ID of the data export created.
    
    **Changes**: New in Zulip 7.0 (feature level 182).
    
  
  Additional properties: false

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  An example JSON error response for when the data export
  exceeds the maximum allowed data export size.
  
  
  Example:
  
  ```json
  {
    "code": "BAD_REQUEST",
    "msg": "Please request a manual export from zulip-admin@example.com.",
    "result": "error"
  }
  ```

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/export/realm' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'export_type=full_with_consent'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/export/realm', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'export_type=full_with_consent',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/export/realm',
    data='export_type=full_with_consent'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
