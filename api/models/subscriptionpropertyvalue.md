# SubscriptionPropertyValue

Type: boolean | integer | string

The new value of the property being modified.

If the property is `"color"`, then `value` is a string
representing the hex value of the user's display
color for the channel. If the property is
`"web_left_sidebar_topics_order"`, then `value` is an integer.
For all other above properties, `value` is a boolean.

**Changes**: Integer values are new in Zulip 14.0 (feature level 525).


Schema: [SubscriptionPropertyValue](/api/models/subscriptionpropertyvalue.md)

Example:

```json
"true"
```

oneOf:
  Type: boolean
  
  The new boolean value for the specified property.
  

  Type: integer
  
  The new integer value for the specified property.
  

  Type: string
  
  The hex value of the user's display color for the channel.
  