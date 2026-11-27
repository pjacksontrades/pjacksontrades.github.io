# PushNotificationAdminActionRequiredError

Type: JsonResponseBase & any & any & any

Schema: [PushNotificationAdminActionRequiredError](/api/models/pushnotificationadminactionrequirederror.md)

allOf:
  Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any

  Type: any
  
  ## Admin action required
  
  A typical failed JSON response for when there is a push notification
  configuration issue on the server, such as invalid credentials,
  an expired plan, or an unregistered organization. Admin action is required.
  
  
  Example:
  
  ```json
  {
    "code": "ADMIN_ACTION_REQUIRED",
    "msg": "Push notification configuration issue on server, contact the server administrator or retry later.",
    "result": "error"
  }
  ```