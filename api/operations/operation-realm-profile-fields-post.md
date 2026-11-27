# Create a custom profile field

`POST /realm/profile_fields`

[Create a custom profile field](/help/custom-profile-fields#add-a-custom-profile-field) in the user's organization.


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

- `name` (optional)
  Type: string
  
  The name of the custom profile field, which appears both in
  the user-facing settings UI for configuring the custom profile
  fields and in the UI displaying a user's profile.
  
  
  Example:
  
  ```json
  "Favorite programming language"
  ```

- `field_type` (required)
  Type: integer
  
  The field type can be any of the supported custom profile field types. See the
  [custom profile fields documentation](/help/custom-profile-fields)
  for more details on what each type means.
  
  - **1**: Short text
  - **2**: Paragraph
  - **3**: Dropdown
  - **4**: Date
  - **5**: Link
  - **6**: Users
  - **7**: External account
  - **8**: Pronouns
  
  **Changes**: Field type `8` added in Zulip 6.0 (feature level 151).
  
  
  Example:
  
  ```json
  3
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
    "id": 9
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `id` (optional)
    Type: integer
    
    The ID for the custom profile field.
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X POST 'https://example.zulipchat.com/api/v1/realm/profile_fields' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-raw 'name=Favorite%20programming%20language&field_type=3&hint=Your%20favorite%20programming%20language.&python=%5Bobject%20Object%5D&java=%5Bobject%20Object%5D&display_in_profile_summary=true&required=true&editable_by_user=true&use_for_user_matching=false'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/realm/profile_fields', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: 'name=Favorite%20programming%20language&field_type=3&hint=Your%20favorite%20programming%20language.&python=%5Bobject%20Object%5D&java=%5Bobject%20Object%5D&display_in_profile_summary=true&required=true&editable_by_user=true&use_for_user_matching=false',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.post(
    'https://example.zulipchat.com/api/v1/realm/profile_fields',
    data='name=Favorite%20programming%20language&field_type=3&hint=Your%20favorite%20programming%20language.&python=%5Bobject%20Object%5D&java=%5Bobject%20Object%5D&display_in_profile_summary=true&required=true&editable_by_user=true&use_for_user_matching=false'.encode('utf-8'),
    headers={
        'Content-Type': 'application/x-www-form-urlencoded',
    },
)
print(response.text)
```
