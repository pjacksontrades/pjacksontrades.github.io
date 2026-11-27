# WebhookUrlOption

Type: Array<object>

An array of optional URL parameter options for the incoming webhook
integration. In the web app, these are used when
[generating a URL for an integration](/help/generate-integration-url).

**Changes**: Before Zulip 12.0 (feature level 485), `input_type`
was named `validator`.

New in Zulip 11.0 (feature level 403). Previously, these optional
URL parameter options were included in the `config_options` object.


Schema: [WebhookUrlOption](/api/models/webhookurloption.md)

Items:
  Type: object
  
  - `key` (optional)
    Type: string
    
    The name of the URL parameter.
    
  
  - `label` (optional)
    Type: string
    
    The label used for the input field in the UI.
    
  
  - `input_type` (optional)
    Type: string
    
    The type of input field this URL parameter maps to in the UI.
    
  
  Additional properties: false