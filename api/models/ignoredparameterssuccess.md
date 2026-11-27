# IgnoredParametersSuccess

Type: JsonResponseBase & any & any

**Changes**: The [`ignored_parameters_unsupported`][ignored_params]
array was added as a possible return value for all REST API endpoint
JSON success responses in Zulip 7.0 (feature level 167).

Previously, it was added to
[`POST /users/me/subscriptions/properties`](/api/update-subscription-settings)
in Zulip 5.0 (feature level 111) and to
[`PATCH /realm/user_settings_defaults`](/api/update-realm-user-settings-defaults)
in Zulip 5.0 (feature level 96). The feature was introduced in Zulip 5.0
(feature level 78) as a return value for the
[`PATCH /settings`](/api/update-settings) endpoint.

A typical successful JSON response with ignored parameters may look like:

[ignored_params]: /api/rest-error-handling#ignored-parameters


Schema: [IgnoredParametersSuccess](/api/models/ignoredparameterssuccess.md)

Example:

```json
{
  "ignored_parameters_unsupported": [
    "invalid_param_1",
    "invalid_param_2"
  ],
  "msg": "",
  "result": "success"
}
```

allOf:
  Reference: [IgnoredParametersBase](/api/models/ignoredparametersbase.md); Type: JsonResponseBase & any

  Type: any
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  Additional properties: false