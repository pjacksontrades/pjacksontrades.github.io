# Update personal message flags for narrow

`POST /messages/flags/narrow`

Add or remove personal message flags like `read` and `starred`
on a range of messages within a narrow.

See also [the endpoint for updating flags on specific message
IDs](/api/update-message-flags).

**Changes**: New in Zulip 6.0 (feature level 155).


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

- `anchor` (required)
  Type: Anchor & any
  
  allOf:
    Reference: [Anchor](/api/models/anchor.md); Type: Anchor
  
    Type: any
    
    Integer message ID to anchor updating of flags. Supports special
    string values for when the client wants the server to compute the anchor
    to use:
    
    - `newest`: The most recent message.
    - `oldest`: The oldest message.
    - `first_unread`: The oldest unread message matching the
      query, if any; otherwise, the most recent message.
    
    
    Example:
    
    ```json
    "43"
    ```

- `include_anchor` (optional)
  Type: boolean
  
  Whether a message with the specified ID matching the narrow
  should be included in the update range.
  
  
  default: true
  
  Example:
  
  ```json
  false
  ```

- `num_before` (required)
  Type: integer
  
  Limit the number of messages preceding the anchor in the
  update range. The server may decrease this to bound
  transaction sizes.
  
  
  minimum: 0
  
  Example:
  
  ```json
  4
  ```

- `num_after` (required)
  Type: integer
  
  Limit the number of messages following the anchor in the
  update range. The server may decrease this to bound
  transaction sizes.
  
  
  minimum: 0
  
  Example:
  
  ```json
  8
  ```

- `narrow` (required)
  Type: Array<object | Array<string>>
  
  The narrow you want update flags within. See how to
  [construct a narrow](/api/construct-narrow).
  
  Note that, when adding the `read` flag to messages, clients should
  consider including a narrow with the `is:unread` filter as an
  optimization. Including that filter takes advantage of the fact that
  the server has a database index for unread messages.
  
  **Changes**: See [changes section](/api/construct-narrow#changes)
  of search/narrow filter documentation.
  
  
  default: []
  
  Example:
  
  ```json
  [
    {
      "operand": "Denmark",
      "operator": "channel"
    }
  ]
  ```
  
  Items:
    Type: object | Array<string>
    
    oneOf:
      Type: object
      
      - `operator` (required)
        Type: string
      
      - `operand` (required)
        Type: string | integer | Array<integer>
        
        oneOf:
          Type: string
        
          Type: integer
        
          Type: Array<integer>
          
          Items:
            Type: integer
      
      - `negated` (optional)
        Type: boolean
      
      Additional properties: false
    
      Type: Array<string>
      
      minItems: 2
      
      maxItems: 2
      
      Items:
        Type: string

- `op` (required)
  Type: string
  
  Whether to `add` the flag or `remove` it.
  
  
  enum: ["add","remove"]
  
  Example:
  
  ```json
  "add"
  ```

- `flag` (required)
  Type: string
  
  The flag that should be added/removed. See [available
  flags](/api/update-message-flags#available-flags).
  
  
  Example:
  
  ```json
  "read"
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
    "result": "success",
    "msg": "",
    "processed_count": 11,
    "updated_count": 8,
    "first_processed_id": 35,
    "last_processed_id": 55,
    "found_oldest": false,
    "found_newest": true,
    "ignored_because_not_subscribed_channels": [
      12,
      13,
      9
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `processed_count` (required)
    Type: integer
    
    The number of messages that were within the
    update range (at most `num_before + 1 +
    num_after`).
    
  
  - `updated_count` (required)
    Type: integer
    
    The number of messages where the flag's
    value was changed (at most
    `processed_count`).
    
  
  - `first_processed_id` (required)
    Type: integer; nullable
    
    The ID of the oldest message within the
    update range, or `null` if the range was
    empty.
    
  
  - `last_processed_id` (required)
    Type: integer; nullable
    
    The ID of the newest message within the
    update range, or `null` if the range was
    empty.
    
  
  - `found_oldest` (required)
    Type: boolean
    
    Whether the update range reached backward
    far enough to include very oldest message
    matching the narrow (used by clients doing a
    bulk update to decide whether to issue
    another request anchored at
    `first_processed_id`).
    
  
  - `found_newest` (required)
    Type: boolean
    
    Whether the update range reached forward far
    enough to include very oldest message
    matching the narrow (used by clients doing a
    bulk update to decide whether to issue
    another request anchored at
    `last_processed_id`).
    
  
  - `ignored_because_not_subscribed_channels` (optional)
    Type: Array<integer>
    
    Only present if the flag is `read` and the operation is `remove`.
    
    Zulip has an invariant that all unread messages must be in channels
    the user is subscribed to. This field will contain a list of the
    channels whose messages were skipped to mark as unread because the
    user is not subscribed to them.
    
    **Changes**: New in Zulip 10.0 (feature level 355).
    
    
    Items:
      Type: integer
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/messages/flags/narrow' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'include_anchor=false&num_before=4&num_after=8&narrow=%5Bobject%20Object%5D&op=add&flag=read'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/messages/flags/narrow', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'include_anchor=false&num_before=4&num_after=8&narrow=%5Bobject%20Object%5D&op=add&flag=read',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/messages/flags/narrow',
    data='include_anchor=false&num_before=4&num_after=8&narrow=%5Bobject%20Object%5D&op=add&flag=read'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
