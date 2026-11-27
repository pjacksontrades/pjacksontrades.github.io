# Principals

Type: Array<string> | Array<integer>

A list of user IDs (preferred) or Zulip API email
addresses of the users to be subscribed to or unsubscribed
from the channels specified in the `subscriptions` parameter.

If not provided, then the requesting user/bot will be
subscribed/unsubscribed from the specified channels.

**Changes**: Before Zulip 3.0 (feature level 9), only the
Zulip API email address string format was supported.


Schema: [Principals](/api/models/principals.md)

Example:

```json
[
  11
]
```

oneOf:
  Type: Array<string>
  
  Items:
    Type: string

  Type: Array<integer>
  
  Items:
    Type: integer