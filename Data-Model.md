# Project

* slug (unique)
* prefix (to form issue key, unique, immutable)
* name

# Issue

* key (index)
* type (FK)
* title
* description (Markdown)
* status (FK)
* creation datetime
* last modification datetime
* start date (optional, for "on hold" tickets)
* due date (optional)
* creator (user FK, null)
* assignee (user FK, null)
* priority (plain integer)
* parent (Issue FK, null, strictly single-level parentage hierarchy)

# Issue Type

* slug (unique)
* name
* color/icon?

# Status

* issue type (FK) (maybe? or should they be shared?)
* slug (unique)
* name
* category (closed, open, ...)

# Transition

* issue type (FK)
* name
* verb(s)
* from statuses (M2M)
* to status (FK)
* initial (bool; this transition decides the initial status of an issue)