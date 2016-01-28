# Project

* slug (unique)
* prefix (to form issue key, unique, immutable)
* name

# Issue

* key (index)
* type (FK)
* title
* status (FK)
* the usual date stuff
* creator (user FK)

# Issue Type

* slug (unique)
* name
* color/icon?

# Status

* issue type (FK) (maybe? or should they be shared?)
* slug (unique)
* name
* category (initial, closed, open, ...)

# Transition

* issue type (FK)
* name
* verb(s)
* from statuses (M2M)
* to status (FK)