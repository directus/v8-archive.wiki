## Table Overview

| Name                          | Description                    
| ----------------------------- | -------------------------------
| `directus_activity`           | Log of all actions (eg: item updates) performed through the API (or App)
| `directus_activity_read`      | Tracks if a user has seen an Activity/Message item
| `directus_collection_presets` | User's collection preferences and bookmarks for Item Listing page
| `directus_collections`        | Information for database tables (collections) managed by Directus
| `directus_fields`             | Information for database columns (fields) and their interfaces
| `directus_files`              | Metadata for all files and embeds added to Directus
| `directus_folders`            | Nestable virtual directories used to organize Directus files
| `directus_migrations`         | Database schema changes for upgrades/downgrades created by Phinx
| `directus_permissions`        | Defines specific API access rules for a specific Role
| `directus_relations`          | Keys and junctions for field-level relationships between collections
| `directus_revisions`          | The delta and full data snapshot for all item Activity (eg: updates)
| `directus_roles`              | Listing of user roles that group together sets of permissions
| `directus_settings`           | Ad-hoc key-value-pairs for storing Global and Extension settings
| `directus_user_roles`         | Junction table allowing users to possess multiple roles
| `directus_users`              | Directory of all App and API Users

## Table Details

### `directus_activity`

TODO

| Collection                  | Field                      | Datatype          | 
|-----------------------------|----------------------------|-------------------| 
| directus_activity           | id                         | INT               | 
| directus_activity           | type                       | VARCHAR(45)       | 
| directus_activity           | action                     | VARCHAR(45)       | 
| directus_activity           | user                       | INT               | 
| directus_activity           | datetime                   | DATETIME          | 
| directus_activity           | ip                         | VARCHAR(50)       | 
| directus_activity           | user_agent                 | VARCHAR(255)      | 
| directus_activity           | collection                 | VARCHAR(64)       | 
| directus_activity           | item                       | VARCHAR(255)      | 
| directus_activity           | comment                    | TEXT              | 
| directus_activity_seen      | id                         | INT               | 
| directus_activity_seen      | activity                   | INT               | 
| directus_activity_seen      | user                       | INT               | 
| directus_activity_seen      | read                       | TINYINT           | 
| directus_activity_seen      | archived                   | TINYINT           | 
| directus_collection_presets | id                         | INT               | 
| directus_collection_presets | title                      | VARCHAR(255)      | 
| directus_collection_presets | user                       | INT               | 
| directus_collection_presets | group                      | INT               | 
| directus_collection_presets | collection                 | VARCHAR(64)       | 
| directus_collection_presets | search_query               | VARCHAR(100)      | 
| directus_collection_presets | filters                    | TEXT              | 
| directus_collection_presets | view_type                  | VARCHAR(100)      | 
| directus_collection_presets | view_query                 | TEXT              | 
| directus_collection_presets | view_options               | TEXT              | 
| directus_collections        | id                         | INT               | 
| directus_collections        | collection                 | VARCHAR(64)       | 
| directus_collections        | item_name_template         | VARCHAR(255)      | 
| directus_collections        | preview_url                | VARCHAR(255)      | 
| directus_collections        | hidden                     | TINYINT (boolean) | 
| directus_collections        | single                     | TINYINT (boolean) | 
| directus_collections        | translation                | TEXT              | 
| directus_collections        | comment                    | VARCHAR(255)      | 
| directus_collections        | icon                       | VARCHAR(20)       | 
| directus_fields             | id                         | INT               | 
| directus_fields             | collection                 | VARCHAR(64)       | 
| directus_fields             | field                      | VARCHAR(64)       | 
| directus_fields             | type                       | VARCHAR(64)       | 
| directus_fields             | relationship_type          | ???               | 
| directus_fields             | interface                  | VARCHAR(64)       | 
| directus_fields             | options                    | TEXT              | 
| directus_fields             | locked                     | TINYINT (boolean) | 
| directus_fields             | translation                | TEXT              | 
| directus_fields             | readonly                   | ???               | 
| directus_fields             | required                   | TINYINT (boolean) | 
| directus_fields             | sort                       | INT               | 
| directus_fields             | view_width                 | INT               | 
| directus_fields             | note                       | VARCHAR(1024)     | 
| directus_fields             | hidden_input               | TINYINT (boolean) | 
| directus_fields             | validation                 | VARCHAR(255)      | 
| directus_fields             | hidden_list                | TINYINT (boolean) | 
| directus_fields             | group                      | INT               | 
| directus_files              | id                         | INT               | 
| directus_files              | filename                   | VARCHAR(255)      | 
| directus_files              | title                      | VARCHAR(255)      | 
| directus_files              | description                | TEXT              | 
| directus_files              | location                   | VARCHAR(200)      | 
| directus_files              | tags                       | VARCHAR(255)      | 
| directus_files              | width                      | INT               | 
| directus_files              | height                     | INT               | 
| directus_files              | filesize                   | INT               | 
| directus_files              | duration                   | INT               | 
| directus_files              | metadata                   | TEXT              | 
| directus_files              | type                       | VARCHAR(255)      | 
| directus_files              | charset                    | VARCHAR(50)       | 
| directus_files              | embed                      | VARCHAR(200)      | 
| directus_files              | folder                     | INT               | 
| directus_files              | upload_user                | INT               | 
| directus_files              | upload_date                | DATETIME          | 
| directus_files              | storage_adapter            | VARCHAR(50)       | 
| directus_folders            | id                         | INT               | 
| directus_folders            | name                       | VARCHAR(255)      | 
| directus_folders            | parent_folder              | INT               | 
| directus_migrations         | ???                        | ???               | 
| directus_permissions        | id                         | INT               | 
| directus_permissions        | collection                 | VARCHAR(64)       | 
| directus_permissions        | role                       | INT               | 
| directus_permissions        | status                     | VARCHAR           | 
| directus_permissions        | create                     | TINYINT (boolean) | 
| directus_permissions        | read                       | TINYINT (boolean) | 
| directus_permissions        | update                     | TINYINT (boolean) | 
| directus_permissions        | delete                     | TINYINT (boolean) | 
| directus_permissions        | navigate                   | TINYINT (boolean) | 
| directus_permissions        | comment                    | TINYINT (boolean) | 
| directus_permissions        | allowed_statuses           | ???               | 
| directus_permissions        | read_field_blacklist       | VARCHAR(1000)     | 
| directus_permissions        | write_field_blacklist      | VARCHAR(1000)     | 
| directus_relations          | id                         | INT               | 
| directus_relations          | collection_a               | VARCHAR(64)       | 
| directus_relations          | field_a                    | VARCHAR(64)       | 
| directus_relations          | junction_key_a             | VARCHAR(64)       | 
| directus_relations          | junction_collection        | VARCHAR(64)       | 
| directus_relations          | junction_mixed_collections | VARCHAR(64)       | 
| directus_relations          | junction_key_b             | VARCHAR(64)       | 
| directus_relations          | collection_b               | VARCHAR(64)       | 
| directus_relations          | field_b                    | VARCHAR(64)       | 
| directus_revisions          | id                         | INT               | 
| directus_revisions          | activity                   | INT               | 
| directus_revisions          | collection                 | VARCHAR(64)       | 
| directus_revisions          | item                       | VARCHAR(255)      | 
| directus_revisions          | data                       | TEXT              | 
| directus_revisions          | delta                      | TEXT              | 
| directus_revisions          | parent_item                | VARCHAR(255)      | 
| directus_revisions          | parent_collection          | VARCHAR(64)       | 
| directus_revisions          | parent_changed             | TINYINT (boolean) | 
| directus_roles              | id                         | INT               | 
| directus_roles              | name                       | VARCHAR(100)      | 
| directus_roles              | description                | VARCHAR(500)      | 
| directus_roles              | ip_whitelist               | TEXT              | 
| directus_roles              | nav_blacklist              | TEXT              | 
| directus_settings           | id                         | INT               | 
| directus_settings           | scope                      | VARCHAR(64)       | 
| directus_settings           | key                        | VARCHAR(64)       | 
| directus_settings           | value                      | VARCHAR(255)      | 
| directus_user_roles         | id                         | INT               | 
| directus_user_roles         | user                       | INT               | 
| directus_user_roles         | role                       | INT               | 
| directus_users              | id                         | INT               | 
| directus_users              | status                     | INT               | 
| directus_users              | first_name                 | VARCHAR(50)       | 
| directus_users              | last_name                  | VARCHAR(50)       | 
| directus_users              | email                      | VARCHAR(128)      | 
| directus_users              | email_notifications        | TINYINT (boolean) | 
| directus_users              | password                   | VARCHAR(255)      | 
| directus_users              | avatar                     | INT               | 
| directus_users              | company                    | VARCHAR(255)      | 
| directus_users              | title                      | VARCHAR(255)      | 
| directus_users              | locale                     | VARCHAR(8)        | 
| directus_users              | high_contrast_mode         | TINYINT (boolean) | 
| directus_users              | locale_options             | TEXT              | 
| directus_users              | timezone                   | VARCHAR(32)       | 
| directus_users              | last_access                | DATETIME          | 
| directus_users              | last_page                  | VARCHAR(45)       | 
| directus_users              | token                      | VARCHAR(255)      | 
| directus_users              | invite_token               | VARCHAR(255)      | 
| directus_users              | invite_accepted            | TINYINT (boolean) | 