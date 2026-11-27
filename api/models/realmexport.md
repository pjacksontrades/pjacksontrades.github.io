# RealmExport

Type: RealmExport

Object containing details about a
[data export](/help/export-your-organization).


Schema: [RealmExport](/api/models/realmexport.md)

- `id` (optional)
  Type: integer
  
  The ID of the data export.
  

- `acting_user_id` (optional)
  Type: integer
  
  The ID of the user who created the data export.
  

- `export_time` (optional)
  Type: number
  
  The UNIX timestamp of when the data export was started.
  

- `deleted_timestamp` (optional)
  Type: number; nullable
  
  The UNIX timestamp of when the data export was deleted.
  
  Will be `null` if the data export has not been deleted.
  

- `failed_timestamp` (optional)
  Type: number; nullable
  
  The UNIX timestamp of when the data export failed.
  
  Will be `null` if the data export succeeded, or if it's
  still being generated.
  

- `export_url` (optional)
  Type: string; nullable
  
  The URL to download the generated data export.
  
  Will be `null` if the data export failed, if it's
  still being generated, or if this export happened
  on a previous server.
  
  **Changes**: Starting in Zulip 12.1 (feature levels 499-501, and
  506+), this is also `null` for exports that happened on a previous
  server.
  

- `pending` (optional)
  Type: boolean
  
  Whether the data export is pending, which indicates it
  is still being generated, or if it succeeded, failed or
  was deleted before being generated.
  
  Depending on the size of the organization, it can take
  anywhere from seconds to an hour to generate the data
  export.
  

- `export_from_prior_server` (optional)
  Type: boolean
  
  Whether this data export happened on a previous server,
  and thus its tarball is no longer stored on this server.
  This is `true` for records that were carried across a
  realm import; the record is preserved for audit purposes
  but its data is no longer available for download.
  
  **Changes**: New in Zulip 12.1 (feature levels 499-501, and 506+).
  

- `export_type` (optional)
  Type: string
  
  Whether the data export is public, full with consent, or full without consent.
  
  - `public` = Public data export.
  - `full_with_consent` = Public and private data export (with consent), which includes private data
    for users who have granted consent.
  - `full_without_consent` = All public and private data, which includes private data for all users.
  
  **Changes**: Zulip 12.0 (feature level 449) changed the type of
  this field from int to string with `1` being replaced by `public` and
  `2` being replaced by `full_with_consent`. The option `full_without_consent`
  was added for full exports without member consent.
  
  New in Zulip 10.0 (feature level 304). Previously,
  the export type was not included in these objects because only
  public data exports could be created or listed via the API or UI.
  
  
  enum: ["public","full_with_consent","full_without_consent"]

Additional properties: false