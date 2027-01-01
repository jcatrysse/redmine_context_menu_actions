# CHANGELOG

## Unreleased

### Added
* **Export (JSON)** in the issue context menu: one or several issues, with their
  journals, attachments (metadata), relations, subtasks, watchers and
  changesets, as one JSON file. Each entry is exactly what
  `GET /issues/:id.json?include=...` answers the user, rendered by core's API
  view; an issue the API would refuse is listed as skipped with the reason.
  New permission **Export issues (JSON)** (`export_issues_json`, Issue tracking),
  granted to no role. New settings: Export (JSON) (off by default), Issues
  export limit (100, at most 200) and the parts to include (all by default).
  Over the limit nothing is exported and the list says why. With the 5.1
  version of redmine_issue_field_visibility, which hides fields on the issue
  page only, an issue with a field hidden from the user is skipped.

### Changed
* Export (JSON) is always after the core items of the context menu. Add a note and
  Dates stay where the position setting says.
* CI runs Redmine 7.0 (and trunk) on Ruby 4.0 instead of 3.4; the `.codex`
  scripts know Ruby 4.0 exists (`CMA_RUBY_MAX` 4.0).

### Fixed
* The log line for an issue that could not be saved no longer carries the
  error message, for any error: besides a database error's SQL, the message of
  another error can hold the note text too. Class and backtrace remain.
* `.codex/test_setup.sh` provisions the database as root without sudo.
* On Redmine 5.1 with a plugin that defines `sprite_icon`, Dates lost its
  calendar icon and the other items went through that plugin's sprite. Icons now
  follow the Redmine version.
* `.codex/test_plugin.sh` with only options (`--seed 3`, `-e name`) runs the
  specs instead of none, and a run with 0 examples fails.
* `redmine_clone.sh` no longer copies the checkout into itself when
  `REDMINE_DIR` is an absolute path inside the plugin.

## 1.0.0

First release. Requires Redmine 5.1 or later and Ruby 3.0 or later; tested on
5.1, 6.0, 6.1 and 7.0, PostgreSQL and MySQL. No migration.

### Added
* **Add a note** in the issue context menu, for one or several issues, without
  opening them. A dialog with a notes field like core's (toolbar, preview, `#` and
  `@` autocomplete, private notes when allowed); Ctrl+Enter submits, Esc closes
  it at once, the close button, Cancel and leaving the page ask first when
  something typed would be lost. After a save the Last notes block of each saved issue
  is updated in place, without a page reload. A failed issue keeps the
  dialog open with the text and the reason; a retry goes only to the issues that
  failed. When the answer is lost on the way, submitting again is safe: no issue
  gets the same note twice from one dialog.
* **Add a note** link in the Last notes block of the issue list.
* **Dates** in the issue context menu: change or clear start and due date of one
  or several issues, with an optional note. Emptying a filled in date clears it.
  Ported from redmine_issue_todo_lists2 2.2.2, where it was broken in four ways,
  each fixed here: the fields had no ids,
  so labels, the date picker and the Clear checkbox did nothing; the dialog was
  hidden inside the menu; Redmine 6 showed no icon; a validation error left the
  list for the bulk edit page.
* Add a note and Dates sit together in the menu, right above Edit or at its end.
* Settings: each action on or off, and the position of both in the menu.
  A warning when redmine_issue_todo_lists2 before 2.3.0 adds Dates as well.
* All 50 languages Redmine ships.
