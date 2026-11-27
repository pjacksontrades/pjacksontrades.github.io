# RequiredContent

Type: RequiredContent

The content of the message.

Clients should use the `max_message_length` returned by the
[`POST /register`](/api/register-queue) endpoint to determine
the maximum message size.


Schema: [RequiredContent](/api/models/requiredcontent.md)

Example:

```json
"Hello"
```