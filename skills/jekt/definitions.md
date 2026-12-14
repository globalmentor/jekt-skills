---
modified: 2026-12-13
---

# Jekt Definitions

## 1. Projects, Releases, and Components

- A **project** is the scope of its tickets, releases, and components, identified by its project identifier (§3).
- A **release** is the record of a delivery: the point at which a build is made available to someone, such as testers, customers, or the public. It may be created before the delivery so that tickets can target it, and it has been made once it records `jekt/releasedOn`.
- A **component** is a part of the project that a ticket concerns, however the project divides itself: by module, feature, team, or otherwise. The name `components/` inside a component directory is reserved.
- A project, release, or component is **declared** when its directory exists, whatever the directory holds. Declaring is optional: a ticket may belong to a project that is not declared and may name a release or component that is not declared.
- `tickets/` is flat; the tickets of every project coexist as siblings under a single `.jekt/tickets/`, and a ticket belongs to the project whose identifier begins its own.

## 2. Files and Names

- A ticket exists when its directory exists. Every file in an entity directory is optional.
- **Prescribed filenames** are exact; do not vary them: `metadata.yaml`, `description.md` (for projects, releases, and components), `minutes.md`, `summary.md`, `tags.lst`, `links.lst`, and the list files under `jekt/`, each named after its property (§5).
- Files at an entity root not matching a prescribed name or prefix are ad-hoc work products. Files named by another system go in a subdirectory, such as `attachments/` for imported attachments.
- **Description documents:** a ticket's is `description - {Short Title}.md` and begins with a level-one heading holding the ticket's title (§4); the bare form is not used for a ticket. A project's, release's, or component's is `description.md` and holds the description alone: no level-one heading, and any sections under second-level headings.
- **Short titles** in filenames (`description - {Short Title}.md`, `todo - {Short Title}.md`, `designs/{Short Title}.md`, `todos/{Short Title}.md`) are short forms of the documents' titles, chosen when the files are created; a filename need not change when its document's title does. Title Case; short (soft cap of 40 characters, ideally two to four words); letters, digits, spaces, and hyphens are the ordinary characters, and common abbreviations and code-style identifiers such as `IPv6` are acceptable. Never `/`, `\`, `:`, `<`, `>`, `"`, `|`, `?`, `*`, backticks, `$`, control characters, or invisible characters (except those that join or modify a visible character). Avoid a leading `-`, `.`, or `~`. A short title that is the whole filename before `.md`, as a design's is, should not be a name Windows reserves for a device (§3), such as `Aux`.
- **Sidecars:** metadata about a file that is not a Jekt artifact, such as an attachment, is in a file beside it named with its complete name plus `.metadata.yaml`, as in `diagram.png.metadata.yaml`. Only an entity directory has a `metadata.yaml` of its own.
- A **comment filename** may be date-only when the precise time is unknown.

## 3. Identifiers

```
ticket-id    = project-id "-" number
number       = decimal integer (1+ digits)
```

The boundary between the project identifier and the number is the **last hyphen** followed by an all-decimal suffix. A regex such as `^(.+)-(\d+)$` parses the form reliably even when the project identifier contains internal hyphens.

- **Slugs.** The identifiers of projects, tickets, releases, and components are slugs: short, readable strings that can name a directory and be written as one token. A slug is never empty, `.`, or `..`, and never contains `/`, whitespace, control characters, or invisible characters (except those that join or modify a visible character). The recommended form uses letters, combining marks, and digits of any script, with `-`, `.`, `_`, and `+`; does not begin with `-` or `.` or end with `.`; is lowercase and in Unicode Normalization Form C; and is not a name Windows reserves for a device (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, in any case and even with an extension added). Give a slug you choose the recommended form; accept one you are given if it meets the requirements.
- **Project identifier:** also never contains `[`, `]`, or a backtick, and never begins with `@` or `#`. Recommended: lowercase ASCII letters, digits, and hyphens, beginning with a letter; short (commonly 3–8 characters); a compact key rather than the project's name made into a slug. A key taken from another tracker keeps its case.
- **Release identifier:** the release's version (`2.0.3`) once the release is made; a provisional identifier such as `1.3-next` before then. Jekt defines no version grammar.
- **Component identifier:** normally a short form of the component's name, such as `data-pipeline` for Data Pipeline.
- Release and component identifiers are unique within their project, and changing one means renaming its directory and every reference to it. What people call a release or component is its `name` (§5).
- **Project-qualified identifier:** a ticket names a release or component as `{project-id}/{identifier}`, as in `foo/2.0.3` or `foo/data-pipeline`, even one of its own project; the property says which kind. The value maps to the directory by rule: `foo/2.0.3` is `.jekt/projects/foo/releases/2.0.3/`.

**Casing:** identifiers and filenames keep the case in which they are written and are compared exactly, except user identifiers (below), so `FOO-123` and `foo-123` are different identifiers, although two tickets must not have identifiers that differ only in case. An identifier taken from another system keeps its case wherever it is written, including paths, branch names, and Git refs. A reference in text may be written in either case; preserve the case its author used. Two names in one directory should not differ only in case, since the default file systems of Windows and macOS treat them as one.

### User Identifiers

A **user identifier** is a **username** (`jdoe`) or an **email address** (`jdoe@example.com`), told apart by whether `@` appears. A username is the value of an email address's local part: letters, digits, `.`, and the other local-part characters, plus `:` where an identifier is adopted from another system; never `@`, `[`, `]`, `` ` ``, `*`, `"`, `\`, whitespace, a control character, or an invisible character. Case-insensitive, canonical lowercase — normalize in `metadata.yaml` and frontmatter, keep the author's case in prose. Stored bare (`creator: jdoe`); the `@` belongs to a person reference (§4), not to the value.

## 4. Reference Syntax

Use CommonMark shortcut reference links.

| Subject | Form | Example |
|---|---|---|
| Jekt ticket | `[{ticket-id}]` | `[foobar-123]` |
| Person | `[@{username}]` or `[@{local}@{domain}]` | `[@jdoe]`, `[@jdoe@example.com]` |
| External Jira | `[{KEY-NUMBER}]` | `[AUTH-456]` |
| External GitHub issue | `[{owner}/{repo}#{number}]` | `[acme/widget#789]` |

- CommonMark reference-label resolution is **case-insensitive**.
- Reference targets for tickets point to the **ticket directory**, not a file, and are relative to the file that contains the definition: `[foobar-123]: ../foobar-123/` from a ticket's root, `[foobar-123]: ../../foobar-123/` from its `plans/`, `designs/`, or `comments/`. Targets MUST remain within the repository; absolute paths and paths that escape the repository root are prohibited.
- Multiple definitions for the same label: first wins.
- A person reference that resolves to no one (e.g., an imported mention of a removed source account) uses the reserved placeholder `[@?]` in place of an identifier.
- A reference's definition, not the form of its label, shows which system it names: an external reference's definition is a URL, a Jekt ticket's is a ticket directory.
- Releases and components have no reference form: prose names one by its identifier, qualified by its project when the project matters, or by its `name`, as plain text or in a code span.

**Self-reference rule:** do not warn about a missing definition for a ticket's own ID within its own files, do not require one, and do not insert one during edits.

### Headings

A heading or commit subject begins with the bracketed ticket ID. The bracketed ID is **never** followed by a colon. When a colon appears later in the heading, it separates a **kind token** (`Minutes`, `Summary`, `Plan`, `Design`, etc.) from a free-form elaboration of that kind. The description heading and ordinary commit subjects carry no kind token because the ID combined with the elaboration is already self-identifying. Minutes and summary carry one because they have no topic of their own; plans and designs take their topic as the heading, and may add a kind prefix when viewed apart from their directory.

```markdown
# [foobar-123] Auth Token Refresh         # description: the title only, no kind token
# [foobar-123] Minutes                    # kind token, no elaboration
# [foobar-123] Summary: Token Rotation Strategy  # kind token + elaboration after the colon
```

## 5. Vocabulary

Vocabularies are **open**. Extension prefixes (`acme/...`, `github/...`, `jira/...`) are valid and must be preserved.

### General properties

| Property | Type | Meaning |
|---|---|---|
| `name` | scalar | The name people use for an entity, such as a project, release, component, or epic, written as they write it; recorded only where it differs from the identifier. Other files name the entity by its identifier, never by `name`. |
| `tags` | list, `tags.lst` | Categorical classifiers of a ticket (e.g., `security`, `breaking-change`). Open vocabulary. |
| `links` | list, `links.lst` | Links to resources identified by a URL or a relative path (§7). |
| `url` | scalar | The absolute URL of the web page that represents the entity, such as a project's website. |
| `source` | scalar (URI) | The counterpart of an imported ticket, release, or component in the external system; absent for one created natively. At most one at a time — never overwrite a conflicting existing value. |
| `createdAt` | scalar (instant) | The original creation time of a ticket or comment. Overrides the Git-derived creation date when they would differ, as for imported content. |
| `importedAt` | scalar (instant) | When the entity was most recently populated from the external system. |

### `creator` and `author`

User identifiers (§3). `creator` records who created the artifact (audit); `author` attributes its content to whoever composed or stated it (attribution). Optional; an artifact may carry both where they differ. A comment carries `author` and no `creator`.

### `jekt/kind`

| Value | Meaning |
|---|---|
| `bug` | Defect correction |
| `feature` | New capability |
| `improvement` | Existing capability made better |
| `task` | Work other than correcting a defect or adding or improving a capability, such as technical or operational work |

`epic` (a body of work to be broken down into other tickets) and `story` (a requirement stated from a user's perspective) record the types of tickets imported from systems that distinguish them; they are not suggested for native tickets. Default: none.

### `jekt/status`

Workflow stage label. Resolving a ticket sets `jekt/resolution`, records the current instant as `jekt/resolvedAt`, and moves `jekt/status` to `resolved`; closing it moves `jekt/status` to `closed`.

| Value | Meaning |
|---|---|
| `open` | Permitted but not needed; absence is operationally equivalent. |
| `started` | Work has begun. |
| `resolved` | The disposition is decided; conventionally set together with `jekt/resolution`. |
| `closed` | Finalized. Strongly recommended as the terminal stage. |

A ticket is operationally **open** if `jekt/status` is absent or any value other than `closed`, and operationally **resolved** if it is `resolved` or a later stage of the team's workflow. Teams MAY use other values.

### `jekt/resolution`

| Value | Meaning |
|---|---|
| `completed` | Work done as intended |
| `rejected` | Evaluated and deliberately declined |
| `invalid` | Not a real issue or working as designed |
| `duplicate` | Subsumed by another ticket (see `jekt/duplicateOf`) |
| `abandoned` | Work started but stopped |

Default: none. Setting a resolution does not by itself move a ticket that is already operationally **resolved**. Persists across `jekt/status` transitions unless explicitly changed.

### `jekt/resolvedAt`

Scalar (instant). The instant `jekt/resolution` was most recently set, independent of the ticket's `jekt/status`.

### `jekt/priority`

When the work should be done. No default: an absent `jekt/priority` means the ticket has not been prioritized.

| Value | Meaning |
|---|---|
| `blocker` | Blocks progress: a release or other work cannot proceed until it is resolved |
| `urgent` | Requires immediate attention |
| `high` | Resolve soon, ahead of normal work |
| `medium` | Resolve in the normal course of work |
| `low` | Resolve when convenient |
| `trivial` | No urgency; address opportunistically |

### `jekt/severity`

How badly the problem a ticket reports impairs use, regardless of when the work is done. No default.

| Value | Meaning |
|---|---|
| `critical` | The product or a major part of it is unusable, or data is lost or exposed |
| `major` | Core functionality is broken, with no workaround |
| `moderate` | Functionality is impaired, but a workaround exists |
| `minor` | Little effect on use, such as a cosmetic problem |

### People

Scalar user identifiers (§3).

| Property | Meaning |
|---|---|
| `jekt/assignee` | The person accountable for the ticket's work. |
| `jekt/reporter` | The person who raised the matter the ticket describes, who may differ from the ticket's creator and from the author of its description; when absent, the `creator`, so it need not be recorded when it names the creator. |
| `jekt/lead` | The person who leads the work on a project, component, or release and answers for it; a ticket has an assignee instead. |

### Dates

Scalar calendar dates (§6).

| Property | Meaning |
|---|---|
| `jekt/dueOn` | When the work is due: a ticket's due date, or a release's planned delivery date. |
| `jekt/startOn` | When work toward a release is planned to start. |
| `jekt/releasedOn` | When a release was made. |

### Releases and components

Lists on a ticket, each value a project-qualified identifier (§3) on its own line.

| Property | Storage | Meaning |
|---|---|---|
| `jekt/targetReleases` | `jekt/targetReleases.lst` | Releases in which the ticket's work is intended to appear. |
| `jekt/affectedReleases` | `jekt/affectedReleases.lst` | Releases in which the problem the ticket describes is known to be present. |
| `jekt/components` | `jekt/components.lst` | Components the ticket concerns. |

### Estimates

Scalars; an absent estimate is not an estimate of zero.

| Property | Type | Meaning |
|---|---|---|
| `jekt/estimatedPoints` | number, zero or greater | Size of the work in the team's points; comparable only with values on the same scale. |
| `jekt/estimatedTime` | duration | Working time estimated to complete the work. |
| `jekt/remainingTime` | duration | Working time estimated to remain, estimated afresh as work proceeds. |
| `jekt/spentTime` | duration | Total working time recorded as spent. |

### Relations

Values are bare ticket identifiers and may name tickets that are not present. `jekt/partOf` and `jekt/dependsOn` should not form cycles; do not follow one indefinitely.

| Property | Cardinality | Meaning |
|---|---|---|
| `jekt/partOf` | scalar | The ticket this ticket is a piece of, such as its epic or a sub-task's parent. |
| `jekt/dependsOn` | list, `jekt/dependsOn.lst` | Tickets without which this ticket cannot proceed. |
| `jekt/relatesTo` | list, `jekt/relatesTo.lst` | Associated tickets. It has no direction: recorded on either ticket, it relates both. |
| `jekt/duplicateOf` | scalar | The ticket this ticket duplicates; usually set with `jekt/resolution: duplicate`, though either may appear alone. |

## 6. Metadata Storage

- **Scalar properties** live in `metadata.yaml`; a comment's own live in its frontmatter (§7), and those of a file that is not a Jekt artifact in its sidecar (§2).
- **List properties** designated for `.lst` storage — `tags`, `links`, and the lists under `jekt/` — live in their own files, each path mirroring its property name (`tags.lst`, `jekt/targetReleases.lst`); any other list is a YAML list in `metadata.yaml`.
- **Naming:** a property is a bare name or `prefix/name`, with the local part in **camelCase**; the slash is the only namespace separator. A property that applies to resources generally has a bare name (`author`, `tags`, `source`); one that relates specifically to Jekt's project-management entities, operations, or workflows has the prefix `jekt/` (`jekt/status`, `jekt/dueOn`); another organization's or system's properties use its own prefix (`acme/team`, `jira/priority`).
- **Temporal values:** a property ending in `At` is an instant, an RFC 3339 date-time in UTC with `Z` (`2026-02-03T21:45:13Z`), which may have fractional seconds; one ending in `On` is a calendar date, `YYYY-MM-DD`. A duration is an ISO 8601 duration in hours, minutes, and seconds only (`PT2H30M`; two eight-hour working days are `PT16H`), never negative and without a sign.
- **Cardinality is fixed per property.** Scalar properties never appear as lists; list properties never appear as scalars. Polymorphic scalar-or-list properties are forbidden.
- **Open-world semantics.** Absence = absence of assertion. No `null`, no `~`, no empty strings or other sentinels. An empty `metadata.yaml` (a zero-byte file, or one containing only `{}` or comments) is the open-world degree-zero state: the entity exists, no properties yet asserted. Do not delete it on the grounds that it carries no values.
- **Defaults are applied at consumption, never written** into files.
- **No inverse relations stored.** Tickets refer outward only: no `jekt/blocks` mirror of `jekt/dependsOn`, and releases and components do not list their tickets.
- A ticket's **title** (§7) and the **short title** in a filename are not stored properties; neither appears in `metadata.yaml`.

### Preservation vs. Tolerance

- **Preservation** (on round-trip edit): do not destroy unknown YAML properties (including extension prefixes such as `acme/...`), ad-hoc files at an entity root, or existing reference link definitions.
- **Tolerance** (on read): do not reject conforming variations — flow vs. block YAML on input, date-only vs. full-timestamp comment filenames, kebab-case vs. Title-Case ad-hoc filenames.

## 7. Storage Formats

Line endings in Jekt files follow the repository's Git configuration.

| Artifact | Format | Rules |
|---|---|---|
| Prose (description, summary, minutes, plans, designs, comments, TODOs) | Markdown | CommonMark |
| `metadata.yaml` and sidecars | YAML | Bare unquoted keys (slash does not require quoting); block-form sequences on output; no nulls/sentinels |
| `*.lst` | Plain text | One value per line, no header, no trailing whitespace, terminated by a final newline; UTF-8 without a byte order mark; no blank lines or lines beginning with `#`, which are reserved |

Comment files MAY carry a `---`-delimited YAML frontmatter block for `author`, `createdAt`, and `inReplyTo`; no other prose artifact uses frontmatter. `inReplyTo` is a relative reference to the answered comment's file — a sibling in the same ticket by filename alone — and is omitted where the comment answers none.

### `links.lst` lines

Each line is a link in RFC 8288 form: the target in angle brackets — a URL, or a path relative to the entity's directory — followed by `;`-separated parameters. `rel` is required: a registered relation type or an absolute URI, and `related` when nothing more specific applies. Optional: `title` (a label for the target), `relationship` (wording for how the entity relates to the target), `category` (a label filing the link among the entity's links), and `summary` (a short description of the target); `relationship` and `category` are kept as written. A value is a quoted string with `"` and `\` escaped by `\`, and a line break in it is written as a space; `title*` is not used.

```
<https://example.com/reports/2.0-security>; rel="related"; title="Security report"; category="Testing"
```

### `metadata.yaml` example

```yaml
jekt/kind: feature
jekt/status: closed
jekt/resolution: completed
jekt/priority: high
jekt/assignee: jdoe@example.com
creator: asmith
```

### `.lst` examples

`tags.lst`:

```
security
backend
performance
```

`jekt/targetReleases.lst`:

```
foo/2.0.3
foo/2.1
```

### Comment frontmatter example

```yaml
author: jdoe
createdAt: 2026-02-03T21:45:00.353Z
inReplyTo: 2026-02-03T20-10-00Z-54320.md
```

### Derived properties

| Property | Source |
|---|---|
| Title | Level-one heading text of a ticket's description document, following the bracketed ID |
| Created date | Git history of the ticket directory |
| Creator | Git author of the commit that introduced the artifact; an explicit `creator` takes precedence |
| Minutes-entry author | Git commit author of the containing commit |

`author` is never derived. Write it explicitly or leave it unstated.

## 8. Jekt Refs

A **claim ref**, `refs/jekt/ticket-claims/{ticket-id}`, reserves a ticket number on the remote. Refs under `refs/jekt/` are not branches: they do not appear in `git branch` or forge branch UIs, and `git push --all` does not push them, so explicit refspecs are required.

## 9. Minutes

A ticket's `minutes.md` has this form; the Update Minutes procedure writes it.

```markdown
# [{ticket-id}] Minutes

<!-- Categories: Pivot | Insight | Decision | Finding | Lesson | Milestone | Open | Resolved -->

- YYYY-MM-DD **Category**: …
```

The comment lists the recommended categories; the vocabulary is open, and a team may add its own.
