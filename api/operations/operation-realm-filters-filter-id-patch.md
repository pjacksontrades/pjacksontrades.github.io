# Update a linkifier

`PATCH /realm/filters/{filter_id}`

Update a [linkifier](/help/add-a-custom-linkifier), regular
expression patterns that are automatically linkified when they appear
in messages and topics.

**Changes**: New in Zulip 4.0 (feature level 57).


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

- `filter_id` (path, integer, required) - The ID of the linkifier that you want to update.

  Type: integer

Request body: application/x-www-form-urlencoded (required)

Type: object

- `pattern` (required)
  Reference: [LinkifierPattern](/api/models/linkifierpattern.md); Type: LinkifierPattern
  
  The [Python regular
  expression](https://docs.python.org/3/howto/regex.html) that should
  trigger the linkifier.
  
  
  Example:
  
  ```json
  "#(?P<id>[0-9]+)"
  ```

- `url_template` (required)
  Reference: [LinkifierURLTemplate](/api/models/linkifierurltemplate.md); Type: LinkifierURLTemplate
  
  The [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570.html)
  compliant URL template used for the link.
  If you used named groups in `pattern`, you can insert their
  content here with `{name_of_group}`.
  
  **Changes**: New in Zulip 7.0 (feature level 176). This replaced
  the `url_format_string` parameter, which was a format string in which
  named groups' content could be inserted with `%(name_of_group)s`.
  
  
  Example:
  
  ```json
  "https://github.com/zulip/zulip/issues/{id}"
  ```

- `example_input` (optional)
  Type: string; nullable
  
  An example input string that matches the linkifier's pattern.
  This is required for reverse linkifiers. Passing an empty string
  will set this field back to null.
  
  **Changes**: New in Zulip 12.0 (feature level 471).
  
  
  Example:
  
  ```json
  "#1234"
  ```

- `reverse_template` (optional)
  Type: string; nullable
  
  A simple template using `{variable}` for variables that can
  be used to generate the Markdown linkifier syntax, given a
  URL matching the URL template. Passing an empty string
  will set this field back to null.
  
  Server verifies that variables extracted from example_input using
  url_pattern when passed to reverse_template returns example_input
  back to us.
  
  `{{ "{{/}}" }}` can be used for literal `{/}` characters.
  
  **Changes**: New in Zulip 12.0 (feature level 471).
  
  
  Example:
  
  ```json
  "#{id}"
  ```

- `alternative_url_templates` (optional)
  Type: Array<string>
  
  An array of additional [RFC 6570][rfc6570] compliant URL
  template strings that are used for reverse linkification
  (converting pasted URLs to linkifier pattern text). These
  templates have no effect on forward linkification.
  
  [rfc6570]: https://www.rfc-editor.org/rfc/rfc6570.html
  
  **Changes**: New in Zulip 12.0 (feature level e2b257).
  
  
  Example:
  
  ```json
  [
    "https://github.com/zulip/zulip/pull/{id}"
  ]
  ```
  
  Items:
    Type: string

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
curl -X PATCH 'https://example.zulipchat.com/api/v1/realm/filters/5' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'pattern=%23%28%3FP%3Cid%3E%5B0-9%5D%2B%29&url_template=https%3A%2F%2Fgithub.com%2Fzulip%2Fzulip%2Fissues%2F%7Bid%7D&example_input=%231234&reverse_template=%23%7Bid%7D&alternative_url_templates=https%3A%2F%2Fgithub.com%2Fzulip%2Fzulip%2Fpull%2F%7Bid%7D'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/filters/5', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'pattern=%23%28%3FP%3Cid%3E%5B0-9%5D%2B%29&url_template=https%3A%2F%2Fgithub.com%2Fzulip%2Fzulip%2Fissues%2F%7Bid%7D&example_input=%231234&reverse_template=%23%7Bid%7D&alternative_url_templates=https%3A%2F%2Fgithub.com%2Fzulip%2Fzulip%2Fpull%2F%7Bid%7D',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/realm/filters/5',
    data='pattern=%23%28%3FP%3Cid%3E%5B0-9%5D%2B%29&url_template=https%3A%2F%2Fgithub.com%2Fzulip%2Fzulip%2Fissues%2F%7Bid%7D&example_input=%231234&reverse_template=%23%7Bid%7D&alternative_url_templates=https%3A%2F%2Fgithub.com%2Fzulip%2Fzulip%2Fpull%2F%7Bid%7D'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
