# Project

* slug (unique)
* prefix (to form issue key, unique, immutable)
* name

# Issue

* key (string, indexed. JIRA-style, i.e. "FOO-3" if project prefix is "FOO-")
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
* priority (FK)
* FUTURE: parent (Issue FK, null, strictly single-level parentage hierarchy)
* tags (django-taggit?)

# IssueLink

* from issue (FK)
* to issue (FK)
* type (IssueLinkType FK)
* creation datetime
* creator (user FK, null)


# IssueType

* slug (unique)
* name
* noun(s) (for the CLI)
* color/icon?

# Status

* issue type (FK) (maybe? or should they be shared?)
* slug (unique)
* name
* category (closed, open, ...)

# Transition

* issue type (FK)
* name
* verb(s) (for the CLI; "resolve")
* from statuses (M2M)
* to status (FK)
* initial (bool; this transition decides the initial status of an issue)

# LinkType

* slug
* name
* verb(s) (for the CLI, "block")
* forward_name ("improves", "blocks")
* reverse_name ("improved by", "blocked by")

# Priority

* slug
* name
* noun(s) (for the CLI)
* value (lower = lower)