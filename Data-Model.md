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

* slug (unique)
* name
* category (closed, open, ...)
