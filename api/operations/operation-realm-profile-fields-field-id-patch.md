# Update a custom profile field

`PATCH /realm/profile_fields/{field_id}`

Update the configuration of a
[custom profile field](/help/custom-profile-fields) in the user's
organization.

The [type](/api/create-custom-profile-field#parameter-field_type)
of a custom profile field cannot be changed.

At most, 2 custom profile fields can have
[`display_in_profile_summary`](/api/update-custom-profile-field#parameter-display_in_profile_summary)
set to `true` in an organization.

For custom profile fields with type 7 (External account) that use
one of Zulip's configured default external account providers
(e.g., GitHub, LinkedIn, etc.), the field's
[`name`](/api/update-custom-profile-field#parameter-name),
[`hint`](/api/update-custom-profile-field#parameter-hint), and
[`field_data`](/api/update-custom-profile-field#parameter-field_data)
cannot be changed, and attempting to do so will return an error.

**Changes**: Before Zulip 9.0 (feature level 252), the `name`,
`hint`, `field_data`, `required` and `display_in_profile_summary`
parameters were all required in every request, even when their
values were unchanged.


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

- `field_id` (path, integer, required) - The ID of the target custom profile field.

  Type: integer

Request body: application/x-www-form-urlencoded

Type: object

- `name` (optional)
  Type: string
  
  The name of the custom profile field, which appears both in
  the user-facing settings UI for configuring the custom profile
  fields and in the UI displaying a user's profile.
  
  
  Example:
  
  ```json
  "Programming language"
  ```

- `hint` (optional)
  Reference: [CustomProfileFieldHintSchema](/api/models/customprofilefieldhintschema.md); Type: CustomProfileFieldHintSchema
  
  The help text to be displayed for the custom profile field in user-facing
  settings UI for configuring custom profile fields.
  
  
  Example:
  
  ```json
  "Your favorite programming language."
  ```

- `field_data` (optional)
  Reference: [CustomProfileFieldDataSchema](/api/models/customprofilefielddataschema.md); Type: CustomProfileFieldDataSchema
  
  Field types 3 (Dropdown) and 7 (External account) support storing
  additional configuration for the field type in the `field_data` attribute.
  
  For field type 3 (Dropdown), this attribute is a JSON object
  defining the choices and the order they will be displayed in the
  dropdown UI for individual users to select an option.
  
  The interface for field type 7 is not yet stabilized.
  
  See [profile field types](/help/custom-profile-fields#profile-field-types)
  or the [`field_type` parameter](/api/create-custom-profile-field#parameter-field_type)
  for what each field type number means.
  
  
  Example:
  
  ```json
  {
    "python": {
      "text": "Python",
      "order": "1"
    },
    "java": {
      "text": "Java",
      "order": "2"
    }
  }
  ```

- `display_in_profile_summary` (optional)
  Reference: [CustomProfileFieldDisplayInProfileSummarySchema](/api/models/customprofilefielddisplayinprofilesummaryschema.md); Type: CustomProfileFieldDisplayInProfileSummarySchema
  
  Whether clients should display this profile field in the summary section of a
  user's profile (or in a more easily accessible "small profile").
  
  At most 2 profile fields may have this property be true in a given
  organization.
  
  The "Users" profile field is not supported, but that is likely to
  be temporary.
  
  **Changes**: Before Zulip 12.0 (feature level 476), the
  "Paragraph" field type was not supported.
  
  New in Zulip 6.0 (feature level 146).
  
  
  Example:
  
  ```json
  true
  ```

- `required` (optional)
  Reference: [CustomProfileFieldRequiredSchema](/api/models/customprofilefieldrequiredschema.md); Type: CustomProfileFieldRequiredSchema
  
  Whether an organization administrator has configured this profile field as
  required.
  
  Because the required property is mutable, clients cannot assume that a required
  custom profile field has a value. The Zulip web application displays a prominent
  banner to any user who has not set a value for a required field.
  
  **Changes**: New in Zulip 9.0 (feature level 244).
  
  
  Example:
  
  ```json
  true
  ```

- `editable_by_user` (optional)
  Reference: [CustomProfileFieldEditableByUserSchema](/api/models/customprofilefieldeditablebyuserschema.md); Type: CustomProfileFieldEditableByUserSchema
  
  Whether regular users can edit this profile field on their own account.
  
  Note that organization administrators can edit custom profile fields for any user
  regardless of this setting.
  
  **Changes**: New in Zulip 10.0 (feature level 296).
  
  
  Example:
  
  ```json
  true
  ```

- `use_for_user_matching` (optional)
  Reference: [CustomProfileFieldUseForUserMatchingSchema](/api/models/customprofilefielduseforusermatchingschema.md); Type: CustomProfileFieldUseForUserMatchingSchema
  
  Whether this custom profile field should be used to match users in typeahead
  suggestions. Only allowed for Short Text and External Account
  [profile field types](/help/custom-profile-fields#profile-field-types).
  
  This field is only included when its value is `true`.
  
  **Changes**: New in Zulip 12.0 (feature level 455).
  
  
  Example:
  
  ```json
  false
  ```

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

- 400: Bad request.

Content type: application/json

Type: JsonResponseBase & any & any & any

oneOf:
  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when there is no custom profile
    field with the requested ID:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Field id 4 not found.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when another custom profile field
    already uses the requested name:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "A field with that label already exists.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when setting
    `display_in_profile_summary` to `true` would exceed the
    organization's limit of 2 such fields:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Only 2 custom profile fields can be displayed in the profile summary.",
      "result": "error"
    }
    ```

  Type: JsonResponseBase & any & any & any
  
  allOf:
    Reference: [CodedError](/api/models/codederror.md); Type: JsonResponseBase & any & any
  
    Type: any
    
    A typical failed JSON response for when attempting to change the
    `name`, `hint`, or `field_data` of a default external account field:
    
    
    Example:
    
    ```json
    {
      "code": "BAD_REQUEST",
      "msg": "Default custom field cannot be updated.",
      "result": "error"
    }
    ```

## Examples

### cURL

```bash
curl -X PATCH 'https://example.zulipchat.com/api/v1/realm/profile_fields/4' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=Programming%20language&hint=Your%20favorite%20programming%20language.&python=%5Bobject%20Object%5D&java=%5Bobject%20Object%5D&display_in_profile_summary=true&required=true&editable_by_user=true&use_for_user_matching=false'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/profile_fields/4', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=Programming%20language&hint=Your%20favorite%20programming%20language.&python=%5Bobject%20Object%5D&java=%5Bobject%20Object%5D&display_in_profile_summary=true&required=true&editable_by_user=true&use_for_user_matching=false',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.patch(
    'https://example.zulipchat.com/api/v1/realm/profile_fields/4',
    data='name=Programming%20language&hint=Your%20favorite%20programming%20language.&python=%5Bobject%20Object%5D&java=%5Bobject%20Object%5D&display_in_profile_summary=true&required=true&editable_by_user=true&use_for_user_matching=false'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
