# Project

* slug (unique)
* prefix (to form issue key, unique, immutable)
* name

# Issue

* key (index)
* title
* status (FK)
* the usual date stuff
* creator (user FK)

# Status

* slug (unique)
* name
* category (closed, open, ...)
