# Get linkifiers

`GET /realm/linkifiers`

List all of an organization's configured
[linkifiers](/help/add-a-custom-linkifier), regular
expression patterns that are automatically linkified when they appear
in messages and topics.

**Changes**: New in Zulip 4.0 (feature level 54). On older versions,
a similar `GET /realm/filters` endpoint was available with each entry in
a `[pattern, url_format, id]` tuple format.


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
    "msg": "",
    "linkifiers": [
      {
        "pattern": "#(?P<id>[0-9]+)",
        "url_template": "https://github.com/zulip/zulip/issues/{id}",
        "id": 1,
        "example_input": "#1234",
        "reverse_template": "#{id}",
        "alternative_url_templates": [
          "https://github.com/zulip/zulip/pull/{id}"
        ]
      }
    ],
    "result": "success"
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `linkifiers` (optional)
    Type: Array<object>
    
    An ordered array of objects, where each object
    describes a linkifier.
    
    Clients should always process linkifiers in the order given;
    this is important if the realm has linkifiers with overlapping
    patterns. The order can be modified using [`PATCH
    /realm/linkifiers`](/api/reorder-linkifiers).
    
    
    Items:
      Type: object
      
      - `pattern` (optional)
        Type: string
        
        The string regex pattern which represents the pattern that
        should be linkified by this linkifier.
        
      
      - `url_template` (optional)
        Type: string
        
        The [RFC 6570](https://www.rfc-editor.org/rfc/rfc6570.html) compliant
        URL template to be used for linkifying matches.
        
        **Changes**: New in Zulip 7.0 (feature level 176). This replaced `url_format`,
        which contained a URL format string.
        
      
      - `id` (optional)
        Type: integer
        
        The ID of the linkifier.
        
      
      - `example_input` (optional)
        Type: string; nullable
        
        An example input string that matches the linkifier's pattern.
        This is required for reverse linkifiers.
        
        **Changes**: New in Zulip 12.0 (feature level 471).
        
      
      - `reverse_template` (optional)
        Type: string; nullable
        
        A simple template using `{variable}` for variables that can
        be used to generate the Markdown linkifier syntax, given a
        URL matching the URL template.
        
        `{{ "{{/}}" }}` can be used for literal `{/}` characters.
        
        **Changes**: New in Zulip 12.0 (feature level 471).
        
      
      - `alternative_url_templates` (optional)
        Type: Array<string>
        
        An array of additional [RFC 6570][rfc6570] compliant URL
        template strings that are used for reverse linkification
        (converting pasted URLs to linkifier pattern text). These
        templates have no effect on forward linkification.
        
        [rfc6570]: https://www.rfc-editor.org/rfc/rfc6570.html
        
        **Changes**: New in Zulip 12.0 (feature level e2b257).
        
        
        Items:
          Type: string
      
      Additional properties: false
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/realm/linkifiers'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/linkifiers', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/realm/linkifiers')
print(response.text)
```
