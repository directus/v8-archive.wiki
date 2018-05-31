## Table of contents

- Install locally from source
- Database Overview
- Directories structure
- Dependencies
- API Request flow

## Install locally from source

Read [Installing the API locally](https://github.com/directus/api/wiki/Installing-the-API-locally) page.

## Database Overview

| Name                        | Description                    
| --------------------------- | -------------------------------
| directus_activity           | Stores Directus activity.
| directus_activity_read      | Stores whether an activity has been read by an user.
| directus_collection_presets | StOres user preferences of a collection.
| directus_collections        | Stores collections information. These collections are managed by Directus.
| directus_fields             | Stores fields information related to Directus, such as `interface` and `options`.
| directus_files              | Stores all the uploaded files information uploaded through the API.
| directus_folders            | Stores information for the virtual files folders.
| directus_migrations         | Stores the database migrations files information created by Phinx.
| directus_permissions        | Stores roles permission.
| directus_relations          | Stores the fields relationship to another collection. Many to one, one to many and many to manny.
| directus_revisions          | Stores all the changes made to a record.
| directus_roles              | Stores all roles. One role can be assigned to an user which will determine what permission they have.
| directus_settings           | Stores all the global settings, such as result limit and project name.
| directus_user_roles         | Stores all the roles a user belongs to.
| directus_users              | Stores all the user.

### Tables details

#### Table: `directus_activity`
#### Table: `directus_activity_read`
#### Table: `directus_collection_presets`
#### Table: `directus_collections`
#### Table: `directus_fields`
#### Table: `directus_files`
#### Table: `directus_folders`
#### Table: `directus_migrations`
#### Table: `directus_permissions`
#### Table: `directus_relations`
#### Table: `directus_revisions`
#### Table: `directus_roles`
#### Table: `directus_settings`
#### Table: `directus_user_roles`
#### Table: `directus_users`