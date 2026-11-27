# Upload a file

`POST /user_uploads`

[Upload](/help/share-and-upload-files) a single file and get the corresponding URL.

Initially, only you will be able to access the link. To share the
uploaded file, you'll need to [send a message][send-message]
containing the resulting link. Users who can already access the link
can reshare it with other users by sending additional Zulip messages
containing the link.

The maximum allowed file size is available in the `max_file_upload_size_mib`
field in the [`POST /register`](/api/register-queue) response. Note that
large files (25MB+) may fail to upload using this API endpoint due to
network-layer timeouts, depending on the quality of your connection to the
Zulip server.

For uploading larger files, `/api/v1/tus` is an endpoint implementing the
[`tus` resumable upload protocol](https://tus.io/protocols/resumable-upload),
which supports uploading arbitrarily large files limited only by the server's
`max_file_upload_size_mib` (Configured via `MAX_FILE_UPLOAD_SIZE` in
`/etc/zulip/settings.py`). Clients which send authenticated credentials
(either via browser-based cookies, or API key via `Authorization` header) may
use this endpoint to upload files.

**Changes**: The `api/v1/tus` endpoint supporting resumable uploads was
introduced in Zulip 10.0 (feature level 296). Previously,
`max_file_upload_size_mib` was typically 25MB.

[uploaded-files]: /help/manage-your-uploaded-files
[send-message]: /api/send-message


Authentication (security requirement alternatives):

```json
[
  {
    "basicAuth": []
  }
]
```

- basicAuth

Request body: multipart/form-data

Type: object

- `filename` (optional)
  Type: string, binary
  
  Example:
  
  ```json
  "/path/to/file"
  ```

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
    "msg": "",
    "result": "success",
    "uri": "/user_uploads/1/4e/m2A3MSqFnWRLUf9SaPzQ0Up_/zulip.txt",
    "url": "/user_uploads/1/4e/m2A3MSqFnWRLUf9SaPzQ0Up_/zulip.txt",
    "filename": "zulip.txt"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `uri` (optional)
    Type: string
    
    The URL of the uploaded file. Alias of `url`.
    
    **Changes**: Deprecated in Zulip 9.0 (feature level 272). The term
    "URI" is deprecated in [web standards](https://url.spec.whatwg.org/#goals).
    
    
    deprecated: true
  
  - `url` (optional)
    Type: string
    
    The URL of the uploaded file.
    
    **Changes**: New in Zulip 9.0 (feature level 272). Previously,
    this property was only available under the legacy `uri` name.
    
  
  - `filename` (optional)
    Type: string
    
    The filename that Zulip stored the upload as. This usually
    differs from the basename of the URL when HTML escaping is
    required to generate a valid URL.
    
    Clients generating a Markdown link to a newly uploaded file
    should do so by combining the `url` and `filename` fields in the
    response as follows: `[{filename}]({url})`, with care taken to
    clean `filename` of `[` and `]` characters that might break
    Markdown rendering.
    
    **Changes**: New in Zulip 10.0 (feature level 285).
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/user_uploads'
```

### JavaScript

```javascript
const form = new FormData();
const response = await fetch('https://example.zulipchat.com/api/v1/user_uploads', {
  method: 'POST',
  headers: {},
  body: form,
});
console.log(await response.text());
```

### Python

```python
import requests
from contextlib import ExitStack

with ExitStack() as stack:
    files = [
    ]
    response = requests.request('POST', 'https://example.zulipchat.com/api/v1/user_uploads', headers={}, files=files)
    print(response.text)
```
