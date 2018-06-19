There are two fixed user roles that can't be changed by the user:
id = 1 (Admin)
id = 2 (Public)

The Admin role always has permissions for everything in the system. Users can not be assigned to the Public role, it only determines which endpoints can be accessed without authentication.

Currently, a user can only have a single role, but the goal is to add the ability for merging _multiple_ roles per user – with the highest permissions taking affect.