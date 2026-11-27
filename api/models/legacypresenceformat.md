# LegacyPresenceFormat

Type: LegacyPresenceFormat

`{client_name}` or `"aggregated"`: Object containing the details of the user's
presence.

**Changes**: Starting with Zulip 7.0 (feature level 178), this will always
contain two keys, `"website"` and `"aggregated"`, with identical data. The
server no longer stores which client submitted presence updates.

Previously, the `{client_name}` keys for these objects were the names of the
different clients where the user was logged in, for example `website` or
`ZulipDesktop`.


Schema: [LegacyPresenceFormat](/api/models/legacypresenceformat.md)

- `client` (optional)
  Type: string
  
  The client's platform name.
  
  **Changes**: Starting with Zulip 7.0 (feature level 178), this will
  always be `"website"` as the server no longer stores which client
  submitted presence data.
  

- `status` (optional)
  Type: string
  
  The status of the user on this client. Will be either `"idle"`
  or `"active"`.
  
  
  enum: ["idle","active"]

- `timestamp` (optional)
  Type: integer
  
  The UNIX timestamp of when this client sent the user's presence
  to the server with the precision of a second.
  

- `pushable` (optional)
  Type: boolean
  
  Whether the client is capable of showing mobile/push notifications
  to the user.
  
  Not present in objects with the `"aggregated"` key.
  
  **Changes**: Starting with Zulip 7.0 (feature level 178), always
  `false` when present as the server no longer stores which client
  submitted presence data.
  

Additional properties: false