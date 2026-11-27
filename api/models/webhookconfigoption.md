# WebhookConfigOption

Type: Array<object>

An array of configuration options that can be set when creating
a bot user for this incoming webhook integration.

This is an unstable API. Please discuss in chat.zulip.org before
using it.

**Changes**: As of Zulip 11.0 (feature level 403), this
object is reserved for integration-specific configuration options
that can be set when creating a bot user. Previously, this object
also included optional webhook URL parameters, which are now
specified in the `url_options` object.

Before Zulip 10.0 (feature level 318), this field was named `config`,
and was reserved for configuration data key-value pairs.


Schema: [WebhookConfigOption](/api/models/webhookconfigoption.md)

Items:
  Type: object
  
  - `key` (optional)
    Type: string
    
    A key for the configuration option.
    
  
  - `label` (optional)
    Type: string
    
    A human-readable label of the configuration option.
    
  
  - `validator` (optional)
    Type: string
    
    The name of the validator function for the configuration
    option.
    
  
  Additional properties: false