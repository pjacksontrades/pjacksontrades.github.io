# Invite

Type: Invite

A dictionary containing details about an [invitation](/help/invite-new-users).


Schema: [Invite](/api/models/invite.md)

- `id` (optional)
  Type: integer
  
  The ID of the invitation.
  
  Note that email invitations and reusable invitation links are stored
  in different database tables on the server, so each ID is guaranteed
  to be unique in combination with the boolean value of `is_multiuse`,
  e.g. there can only be one invitation with `id: 1` and `is_multiuse:
  true`.
  

- `invited_by_user_id` (optional)
  Type: integer
  
  The [user ID](/api/get-user) of the user who created the invitation.
  
  **Changes**: New in Zulip 3.0 (feature level 22), replacing the `ref`
  field which contained the Zulip display email address of the user who
  created the invitation.
  

- `invited` (optional)
  Type: integer
  
  The UNIX timestamp for when the invitation was created, in UTC seconds.
  

- `expiry_date` (optional)
  Type: integer; nullable
  
  The UNIX timestamp for when the invitation will expire, in UTC seconds.
  If `null`, the invitation never expires.
  

- `invited_as` (optional)
  Type: integer
  
  The [organization-level role](/api/roles-and-permissions) of the user that
  is created when the invitation is accepted.
  Possible values are:
  
  - 100 = Organization owner
  - 200 = Organization administrator
  - 300 = Organization moderator
  - 400 = Member
  - 600 = Guest
  
  
  enum: [100,200,300,400,600]

- `email` (optional)
  Type: string
  
  The email address the invitation was sent to. This will not be present when
  `is_multiuse` is `true` (i.e. the invitation is a reusable invitation link).
  

- `notify_referrer_on_join` (optional)
  Type: boolean
  
  A boolean indicating whether the referrer has opted to receive a direct
  message from [notification bot](/help/configure-automated-notices) when a user
  account is created using this invitation.
  
  **Changes**: New in Zulip 9.0 (feature level 267). Previously,
  referrers always received such direct messages.
  

- `link_url` (optional)
  Type: string
  
  The URL of the reusable invitation link. This will not be present when
  `is_multiuse` is `false` (i.e. the invitation is an email invitation).
  

- `is_multiuse` (optional)
  Type: boolean
  
  A boolean specifying whether the [invitation](/help/invite-new-users) is a
  reusable invitation link or an email invitation.
  

Additional properties: false