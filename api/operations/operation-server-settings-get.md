# Get server settings

`GET /server_settings`

Fetch global settings for a Zulip server.

**Note:** this endpoint does not require any authentication at all, and you can use it to check:

- If this is a Zulip server, and if so, what version of Zulip it's running.
- What a Zulip client (e.g. a mobile app or
  [zulip-terminal](https://github.com/zulip/zulip-terminal/)) needs to
  know in order to display a login prompt for the server (e.g. what
  authentication methods are available).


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
    "authentication_methods": {
      "password": true,
      "dev": true,
      "email": true,
      "ldap": false,
      "remoteuser": false,
      "github": true,
      "azuread": false,
      "google": true,
      "saml": true
    },
    "zulip_version": "5.0-dev-1650-gc3fd37755f",
    "zulip_merge_base": "5.0-dev-1646-gea6b21cd8c",
    "push_notifications_enabled": false,
    "msg": "",
    "is_incompatible": false,
    "email_auth_enabled": true,
    "require_email_format_usernames": true,
    "realm_uri": "http://localhost:9991",
    "realm_url": "http://localhost:9991",
    "realm_name": "Zulip Dev",
    "realm_icon": "https://secure.gravatar.com/avatar/62429d594b6ffc712f54aee976a18b44?d=identicon",
    "realm_description": "<p>The Zulip development environment default organization.  It's great for testing!</p>",
    "realm_web_public_access_enabled": false,
    "result": "success",
    "external_authentication_methods": [
      {
        "name": "saml:idp_name",
        "display_name": "SAML",
        "display_icon": null,
        "login_url": "/accounts/login/social/saml/idp_name",
        "signup_url": "/accounts/register/social/saml/idp_name"
      },
      {
        "name": "google",
        "display_name": "Google",
        "display_icon": "/static/images/authentication_backends/googl_e-icon.png",
        "login_url": "/accounts/login/social/google",
        "signup_url": "/accounts/register/social/google"
      },
      {
        "name": "github",
        "display_name": "GitHub",
        "display_icon": "/static/images/authentication_backends/github-icon.png",
        "login_url": "/accounts/login/social/github",
        "signup_url": "/accounts/register/social/github"
      }
    ]
  }
  ```
  
  - `result` (optional)
    Type: any
  
  - `msg` (optional)
    Type: any
  
  - `ignored_parameters_unsupported` (optional)
    Type: any
  
  - `authentication_methods` (optional)
    Type: object
    
    Each key-value pair in the object indicates whether the authentication
    method is enabled on this server.
    
    **Changes**: Deprecated in Zulip 2.1.0, in favor of the more expressive
    `external_authentication_methods`.
    
    
    deprecated: true
    
    - `password` (optional)
      Type: boolean
      
      Whether the user can authenticate using password.
      
    
    - `dev` (optional)
      Type: boolean
      
      Whether the user can authenticate using development API key.
      
    
    - `email` (optional)
      Type: boolean
      
      Whether the user can authenticate using email.
      
    
    - `ldap` (optional)
      Type: boolean
      
      Whether the user can authenticate using LDAP.
      
    
    - `remoteuser` (optional)
      Type: boolean
      
      Whether the user can authenticate using REMOTE_USER.
      
    
    - `github` (optional)
      Type: boolean
      
      Whether the user can authenticate using their GitHub account.
      
    
    - `azuread` (optional)
      Type: boolean
      
      Whether the user can authenticate using their Microsoft Entra ID account.
      
    
    - `gitlab` (optional)
      Type: boolean
      
      Whether the user can authenticate using their GitLab account.
      
      **Changes**: New in Zulip 3.0 (feature level 1).
      
    
    - `apple` (optional)
      Type: boolean
      
      Whether the user can authenticate using their Apple account.
      
    
    - `google` (optional)
      Type: boolean
      
      Whether the user can authenticate using their Google account.
      
    
    - `saml` (optional)
      Type: boolean
      
      Whether the user can authenticate using SAML.
      
    
    - `openid connect` (optional)
      Type: boolean
      
      Whether the user can authenticate using OpenID Connect.
      
    
    - `discord` (optional)
      Type: boolean
      
      Whether the user can authenticate using their Discord account.
      
      **Changes**: New in Zulip 12.0 (feature level 488).
      
    
    Additional properties: false
  
  - `external_authentication_methods` (optional)
    Type: Array<object>
    
    A list of dictionaries describing the available external
    authentication methods (E.g. Google, GitHub, or SAML)
    enabled for this organization.
    
    The list is sorted in the order in which these
    authentication methods should be displayed.
    
    **Changes**: New in Zulip 2.1.0.
    
    
    Items:
      Type: object
      
      - `name` (optional)
        Type: string
        
        A unique, table, machine-readable name for the authentication method,
        intended to be used by clients with special behavior for specific
        authentication methods to correctly identify the method.
        
      
      - `display_name` (optional)
        Type: string
        
        Display name of the authentication method, to be used in all buttons
        for the authentication method.
        
      
      - `display_icon` (optional)
        Type: string; nullable
        
        URL for an image to be displayed as an icon in all buttons for
        the external authentication method. This URL should be resolved
        relative to the server's base URL.
        
        When `null`, no icon should be displayed.
        
      
      - `login_url` (optional)
        Type: string
        
        URL to be used to initiate authentication using this method.
        
      
      - `signup_url` (optional)
        Type: string
        
        URL to be used to initiate account registration using this method.
        
      
      Additional properties: false
  
  - `zulip_feature_level` (optional)
    Type: integer
    
    An integer indicating what features are
    available on the server. The feature level increases monotonically;
    a value of N means the server supports all API features introduced
    before feature level N. This is designed to provide a simple way
    for client apps to decide whether the server supports a given
    feature or API change. See the [changelog](/api/changelog) for
    details on what each feature level means.
    
    **Changes**: New in Zulip 3.0 (feature level 1). We recommend using an
    implied value of 0 for Zulip servers that do not send this field.
    
  
  - `zulip_version` (optional)
    Type: string
    
    The server's version number. This is often a release version number,
    like `2.1.7`. But for a server running a [version from Git][git-release],
    it will be a Git reference to the commit, like `5.0-dev-1650-gc3fd37755f`.
    
    [git-release]: https://zulip.readthedocs.io/en/latest/overview/release-lifecycle.html#git-versions
    
  
  - `zulip_merge_base` (optional)
    Type: string
    
    The `git merge-base` between `zulip_version` and official branches
    in the public
    [Zulip server and web app repository](https://github.com/zulip/zulip),
    in the same format as `zulip_version`. This will equal
    `zulip_version` if the server is not running a fork of the Zulip server.
    
    This will be `""` if unavailable.
    
    **Changes**: New in Zulip 5.0 (feature level 88).
    
  
  - `push_notifications_enabled` (optional)
    Type: boolean
    
    Whether mobile/push notifications are configured.
    
  
  - `is_incompatible` (optional)
    Type: boolean
    
    Whether the Zulip client that has sent a request to this endpoint is
    deemed incompatible with the server.
    
  
  - `email_auth_enabled` (optional)
    Type: boolean
    
    Setting for allowing users authenticate with an email-password
    combination.
    
  
  - `require_email_format_usernames` (optional)
    Type: boolean
    
    Whether all valid usernames for authentication to this
    organization will be email addresses. This is important
    for clients to know whether to do client side validation
    of email address format in a login prompt.
    
    This value will be false if the server has [LDAP
    authentication][ldap-auth] enabled with a username and
    password combination.
    
    [ldap-auth]: https://zulip.readthedocs.io/en/latest/production/authentication-methods.html#ldap-including-active-directory
    
  
  - `realm_uri` (optional)
    Type: string
    
    The organization's canonical URL. Alias of `realm_url`.
    
    **Changes**: Deprecated in Zulip 9.0 (feature level 257). The term
    "URI" is deprecated in [web standards](https://url.spec.whatwg.org/#goals).
    
    
    deprecated: true
  
  - `realm_url` (optional)
    Type: string
    
    The organization's canonical URL.
    
    **Changes**: New in Zulip 9.0 (feature level 257), replacing the
    deprecated `realm_uri`.
    
  
  - `realm_name` (optional)
    Type: string
    
    The organization's name (for display purposes).
    
  
  - `realm_icon` (optional)
    Type: string
    
    The URL for the organization's logo formatted as a square image,
    used for identifying the organization in small locations in the
    mobile and desktop apps.
    
  
  - `realm_description` (optional)
    Type: string
    
    HTML description of the organization, as configured by the [organization
    profile](/help/create-your-organization-profile).
    
  
  - `realm_web_public_access_enabled` (optional)
    Type: boolean
    
    Whether the organization has enabled the creation of
    [web-public channels](/help/public-access-option) and
    at least one web-public channel on the server currently
    exists. Clients that support viewing content
    in web-public channels without an account can
    use this to determine whether to offer that
    feature on the login page for an organization.
    
    **Changes**: New in Zulip 5.0 (feature level 116).
    
  
  Additional properties: false

## Examples

### cURL

```bash
curl -X GET 'https://example.zulipchat.com/api/v1/server_settings'
```

### JavaScript

```javascript
const response = await fetch('https://example.zulipchat.com/api/v1/server_settings', {
  method: 'GET',
});

const data = await response.text();
```

### Python

```python
import requests

response = requests.get('https://example.zulipchat.com/api/v1/server_settings')
print(response.text)
```
