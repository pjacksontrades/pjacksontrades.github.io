# MessageRetentionDays

Type: string | integer

Number of days that messages sent to this channel will be stored
before being automatically deleted by the [message retention
policy](/help/message-retention-policy). Two special string format
values are supported:

- `"realm_default"`: Return to the organization-level setting.
- `"unlimited"`: Retain messages forever.

**Changes**: Prior to Zulip 5.0 (feature level 91), retaining
messages forever was encoded using `"forever"` instead of
`"unlimited"`.

New in Zulip 3.0 (feature level 17).


Schema: [MessageRetentionDays](/api/models/messageretentiondays.md)

Example:

```json
"20"
```

oneOf:
  Type: string

  Type: integer