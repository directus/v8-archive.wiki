There are two fixed user roles that can't be changed by the user:
id = 1 (Admin)
id = 2 (Public)

The admin group by default has permissions to do everything. The public role isn't really a role that users can be assigned to, but instead is used to allow endpoints to be used without authentication. We store it in the roles table so we don't have to create an additional table that has the same columns.