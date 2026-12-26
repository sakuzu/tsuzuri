# Tsuzuri schema

This document has no version of its own: it is of the version in the title of
[protocol.md](protocol.md) ([protocol.md, section 20](protocol.md#20-versions-of-the-protocol)).

A product gives the core one schema: the kinds of its records, the parents each kind may be
placed under, and the type, the merge and the writers of each field. The rules read the schema
and nothing else of the product, so one implementation of the rules serves every product, and
a product never writes rules of its own.

## 1. The form

A schema is a JSON object.

```json
{
  "name": "example.drawing",
  "version": "1.0",
  "coordinateSystem": "<system>",
  "kinds": {
    "<kind>": {
      "parents": ["$root", "<kind>"],
      "fields": { "<name>": { "type": "string" } },
      "prefixes": { "<start of names>": {} }
    }
  }
}
```

| Member | Value |
| --- | --- |
| `name` | the name of the schema |
| `version` | its version, `MAJOR.MINOR` ([section 1.4](#14-versions)) |
| `coordinateSystem` | the name of the system of x and y of the points of its shapes (optional): its standard name where it has one (`OGC:CRS84`), else a name the product gives (`plane`). It is the system the manifests of the blocks of the document name ([Tabane, section 7][tabane-7-a-manifest]). The rules do not read it. What the values of z and m are measured from is not in the schema: each shape that has them names it in its value ([section 1.6](#16-axes)) |
| `kinds` | the kinds by name. A name has 1 or more characters and does not start with `$` |
| `extensions` | the extensions the document needs, by the name of their capability, each with its major version as a number (optional): `{"<extension>": 1}`. A replica that does not have one of them at that major version does not open the document ([protocol.md, section 22](protocol.md#22-extensions)) |

An extension may add members to a schema
([protocol.md, section 22](protocol.md#22-extensions)).

### 1.1 A kind

| Member | Value |
| --- | --- |
| `parents` | the kinds a record of the kind may be placed under, and `$root` for the root of the document. Empty when the records of the kind are not placed |
| `fields` | the fields by name (optional) |
| `prefixes` | fields by the start of their names (optional): `p.` names every attribute, for instance. Of two prefixes that match a name, the longer wins; a name in `fields` wins over every prefix |
| `bulk` | `true` when the records of the kind are many (the figures of a drawing, the rows of imports). The rules do not read it; a sequencer that checks the small records does not hold the records of a bulk kind ([protocol.md, section 19.1](protocol.md#191-the-check-of-the-small-records)). A kind no schema names is bulk |
| `columns` | for a kind whose records are rows of blocks: the columns of its rows, and the fields of a record each holds ([section 1.5](#15-blocks)). The rules do not read it |
| `addedIn` | the minor version that added the kind (absent for the kinds of the major version) |

### 1.2 A field

| Member | Value |
| --- | --- |
| `type` | `any` (the default), or the kind of its values ([protocol.md, section 4](protocol.md#4-values)): `string`, `number`, `bigint` (a big integer), `decimal`, `boolean`, `bytes`, `date`, `time`, `datetime`, `duration`, `reference`, `object` or `array` |
| `nullable` | whether null is a value of the field besides its type (`true` when omitted) |
| `merge` | `register` (the default), `max`, `shape` or `text` ([section 2](#2-merges)) |
| `serverOnly` | `true` when only the writers of servers write it |
| `points` | for a `shape` field whose values are objects: the key of the object that holds the points |
| `axes` | for a `shape` field of `points`: the key of the object, other than that of `points`, that says which values its points have beyond x and y, and what each is measured from ([section 1.6](#16-axes)). When omitted, a point is any number of finite numbers |
| `addedIn` | the minor version that added the field (absent for the fields of the major version) |

A value that does not fit its field is malformed, and the operation that writes it is `invalid`.

### 1.3 What the schema does not name

The core keeps what the schema does not name, so a replica of an older product never drops what
a newer one wrote.

- A field the schema does not name holds any value, merges as a register, and is written by
  anyone
- A kind the schema does not name may hold any field, may be placed under any parent and may be
  the parent of any kind

### 1.4 Versions

The version of a schema is `MAJOR.MINOR`.

- A minor version only adds: kinds, and fields of a kind (by name or by prefix). Each has `addedIn`,
  the minor version that added it. It changes nothing that is there. It adds no member to
  `columns` of a kind that is there (of the major version, or added by an earlier minor version):
  a field it adds to such a kind is held by a prefix column the kind has, or waits for the next
  major version
- Anything else (a parent added to a kind, a type, a merge or the writers of a field changed, a
  kind or a field taken away) is a new major version
- The rules leave open what a minor version added: they take such a kind or field as one no
  schema names ([section 1.3](#13-what-the-schema-does-not-name)) until the next major version,
  where `addedIn` goes away. So replicas of `1.0` and `1.3` decide every batch the same way, and a
  sequencer accepts every replica of the major version of the document while the replicas move
  to a newer minor version one by one
- A writer that knows a kind or field added by a minor version checks it before it writes a
  batch; the rules do not. A field that needs a merge other than a register (`max` works on any
  field, `shape` does not) takes a major version to be merged
- A replica whose name or major version differs from the document's is refused
  ([protocol.md, section 11.3](protocol.md#113-welcome))
- A document moves to a new major version under its id, when its product chooses: a job of a
  server writes one batch that names the snapshot of the document changed to the new major version
  and that version (`migrate`, [protocol.md, section 7.4](protocol.md#74-the-document)). The
  batches after it are read with the new major version

### 1.5 Blocks

A block of the Tabane format ([protocol.md, Appendix A](protocol.md#appendix-a-blocks-in-the-tabane-format))
holds rows. Every row has an id and a place, and a row of a snapshot what made it, whether it is
deleted and the revisions of its cells; every row holds its other values in columns, each of a name
and of one of four kinds
([Tabane, section 4.1][tabane-41-the-columns]): `shape` (points nested 0
to 3 deep, with a name), `flag` (a flag a row has or not), `value` (one value per row) and `struct`
(an object per row, written as a column per key). The member `columns` of a kind names the columns of
its rows and says which fields of a record each holds:

```json
"columns": {
  "<a shape column>": { "type": "shape", "field": "<field>", "name": "<key>", "others": "<column>", "closedDepth": { "<name of a shape>": 1 } },
  "<a flag column>": { "type": "flag", "field": "<field>", "inverted": true },
  "<a value column>": { "type": "value", "field": "<field>" },
  "<a value column of an object>": { "type": "value", "prefix": "<start of names>" },
  "<a struct column>": { "type": "struct", "prefix": "<start of names>" }
}
```

| Member | Value |
| --- | --- |
| `type` | the type of the column: `shape`, `flag`, `value` or `struct` |
| `field` | for a `shape`, a `flag` or a `value` column: the field it holds. The field of a `shape` column merges as `shape`; the field of a `flag` column is of the type `boolean` |
| `prefix` | for a `struct` column, and for a `value` column in place of `field`: the start of the names of the fields it holds as the keys of an object. Of the prefix `s.`, the key `color` is the field `s.color` |
| `name` | for a `shape` column of a field whose values are objects (`points`, [section 1.2](#12-a-field)): the key of the object that holds the name of the shape, a string. When omitted, a shape has no name (the empty string) |
| `others` | for a `shape` column of a field whose values are objects: the name of a `value` column that holds the other keys of the object (those that are neither its points nor its name, the key of `axes` among them), as an object. It is not a member of `columns`. When omitted, the object has no other key |
| `closedDepth` | for a `shape` column: the lists a row holds closed, by the name of their shape: the depth of the lists, a list of points being of depth 1 (`{"Polygon": 1}`) |
| `inverted` | for a `flag` column: `true` when a row has the flag where the field is `false`, so that a column `hidden` holds a field `visible` |

A field is in one column at most, no prefix starts another, and no field of a column starts with a
prefix. A block has one `shape` column at most. A field merged as `text` is in a `value` or a
`struct` column as its string. The ids of its characters are those of the write that made it whole
([protocol.md, section 3.3](protocol.md#33-element-ids)), which a row gives as it gives those of the
elements of a shape without `$elements` (below). A text changed character by character keeps the
table of its characters, which a column does not hold: a row of a block of an import holds its
string as a reader sees it, and a row of a snapshot does not hold it (`textEdited`, below).

The values of a row are the fields of its record:

- A `shape` column: the value of a row (a name, a depth and the points) is the field. For a field
  of `points`, it is an object: the points under the key `points` of the field names, the name
  under the key `name` names, and the keys of the `others` column. For a field without `points`,
  it is the points. The depth of a shape written is the number of lists from its root to its
  points, the same for every point, or for a shape of no point that of its deepest list (`[]` is
  of depth 1). A row of no value in the column has no such field, and a record without the field
  is written with no value in it
- A `flag` column: the field is `true` where the row has the flag and `false` where it has not
  (the other way with `inverted`). A record written has the flag where the field is `true` (`false`
  with `inverted`), so a block of rows whose flags are what a row without the flag says holds no
  column of them
- A `value` column of a field: the field is the value of the row. A row of no value has no such
  field, and a record without the field is written with no value
- A `value` column of a prefix: the value of a row is an object whose keys are the fields of the
  prefix. A record is written with an object of them, the empty object when it has none
- A `struct` column: the same, but a record without such fields is written with no value

The other parts of a row are the same for every kind:

- Id: the id of the record is that of its row in a block of a snapshot. A row of a block of an
  import holds a neutral id that no reader uses ([protocol.md, Appendix
  A](protocol.md#appendix-a-blocks-in-the-tabane-format)): its record has the id its attach gives
  it, of the writer of the attach, numbered `first` plus the number of the row in the attach
  ([protocol.md, section 7.2](protocol.md#72-blocks))
- Place: for a row of a block of an import, the parent of the attach and its key followed by the
  suffix of the number of the row in the attach ([protocol.md, section
  5.2](protocol.md#52-places-and-the-order-of-children)): the parent and the stem the block holds
  are not read. For a row of a snapshot, the parent and the key of the row
  ([below](#rows-of-a-snapshot))
- What made the record: what made the row (`created`, `[serial, writer, batchNumber]`); a row that
  says nothing (a row of an import) was made by its attach. When a snapshot shares the row, the
  manifest says what made the record, whether it is deleted, and its revisions
  ([protocol.md, section 13.1](protocol.md#shared-rows))
- Deleted: the deleted flag of the row
- Revisions: the revisions of the cells of the row. A cell is a field name, `$place` or
  `$deleted` for those revisions, `$base` for the replace since (the default revision), and
  `$elements` for the writer and batch of the ids of the elements of the shape when they are not
  those of the cell of the field or, without one, of what made the row (the rows an attach made:
  the writer of the attach and the batch 0). Its serial is 0: it is no revision. Another name of
  `$` is not one, but for the cells of a row of a snapshot ([below](#rows-of-a-snapshot))

Reading a row:

- The points of a row are in the dimensions of its page
  ([Tabane, section 4.2][tabane-42-shapes]), `xy`, `xyz`, `xym` or
  `xyzm`
- For a field of `axes`, the axes of the row are those its value names in the `others` column (x
  and y only without the key). A point of the record is x, y and the value of each of its axes, at
  the place of that axis in the dimensions of the page. A NaN at the place of one of its axes
  is null in the record, and a null of the record is NaN in the row, one for the other, so a point
  keeps the number of its axes. An axis its value names that has no place in the dimensions of
  the page (`m` of a page of `xyz`) refuses the row. A NaN at a place that is not one of
  its axes is left out; a value that is not NaN there refuses the row. A NaN or an infinity in x
  or y, or an infinity in z or m, refuses the row
- For a field without `axes`, a point may end with NaN (the dimensions the block has and the point
  does not): they are left out of the point. A NaN before a value, or an infinity, refuses the row
- A list of the depth `closedDepth` gives for the name of its shape is open in a record: a list whose
  last point is its first (every value, bit for bit), of 2 points or more, loses the last. So two
  writers that move the first point of such a list never open it, and a list a row of an import
  holds closed, as its file had it, is open in the record. The rules know nothing of it, and a
  shape whose name `closedDepth` does not give keeps its points as the row has them
- The elements of the shape have the ids of the write that made the field whole: the cell
  `$elements`, else the revision of the cell of the field, else what made the row, else the writer
  of the attach and the batch 0 ([protocol.md, section 3.3](protocol.md#33-element-ids)). The
  characters of a text have the ids of the write that made it whole, given the same way without
  `$elements`

Writing a record as a row is the other way: every list `closedDepth` gives gets its first point
again at its end (so a record whose list is closed already has that point twice at the end of its
row, and reads back as it was). A row of a block of an import holds the values of the record only,
with the neutral id and place of the block ([protocol.md, Appendix
A](protocol.md#appendix-a-blocks-in-the-tabane-format)): what made the record, its tombstone and its
revisions are not written, and the ids of the elements of its shapes and of the characters of its
texts are not read. In a row of a snapshot, what made the record is `created`, its revisions and the
replace since are the revisions of the cells, and `$elements` is written when the ids of the
elements are not those of what made the record, or those of the revision of the cell of the field
when it has one. The dimensions of the row are the axes of its value for a field of `axes` (`xy`,
`xyz`, `xym` or `xyzm`), each null of a point written as NaN. For a field without `axes`, they are
those of its longest point, of 2 (`xy`, also for a shape of no point), 3 (`xyz`) or 4 values
(`xyzm`), and a shorter point gets NaN at its end. A row of no shape has none. A record cannot be a
row, or a row a record, for one of these reasons:

| Reason | When |
| --- | --- |
| `columnsMissing` | the kind has no `columns` |
| `placeMissing` | for a row of a snapshot: the record is not placed. A row of a block of an import takes the place of its attach |
| `fieldOutsideColumns` | a field of the record is none of the columns |
| `columnOutsideFields` | the row holds a value in a column that is not a member of `columns`, the `others` column of its shape, or a column of a row of a snapshot |
| `shapeUnsupported` | the shape field is null, or the record holds it and it is not points nested 0 to 3 deep of one depth, its name is not a string, it has keys no column holds, its points do not fit its axes ([section 1.6](#16-axes)), a point of a field without `axes` has 1 value or more than 4, or a shape of a row is not one (a point of no value, of NaN before a value of a field without `axes`, of a value at a place that is not one of its axes, of NaN or an infinity in x or y, or of an infinity; points not of its depth; a name for a column without `name`; axes that are not those of [section 1.6](#16-axes), or an axis its value names that has no place in the dimensions of its page) |
| `flagInvalid` | a flag field is absent or not a boolean |
| `valueUnsupported` | a value of a row is not a value of the protocol (a row of a block holds a value of every kind), or makes the value of a field nest more than 24 deep ([protocol.md, section 4](protocol.md#4-values)), or is not one of its column (a flag that is not a boolean, a value of a `struct` column, of a `value` column of a prefix or of an `others` column that is not an object, an `others` column of a row of no shape), or a column of a row of a snapshot is not as [below](#rows-of-a-snapshot) |
| `textEdited` | for a row of a snapshot: a field merged as `text` was changed character by character since it was written whole (it keeps the table of its characters, [protocol.md, section 5.6](protocol.md#56-texts)). The columns do not hold the ids of its characters, nor does a row of a snapshot (a row of a block of an import holds its string): a snapshot holds such a record outside its blocks ([protocol.md, section 13.1](protocol.md#131-snapshots)). A text that a `set` of the field wrote whole keeps the table of its characters after a replace ([protocol.md, section 8.9](protocol.md#89-replace)) |
| `revisionInvalid` | a revision of a cell of a row is not a write, or names no target |

A record written as a row of a snapshot is refused for `columnsMissing`, `placeMissing` and
`textEdited` only. A row of a snapshot of a record of an opaque id holds the opaque id as a text
id of Tabane ([protocol.md, Appendix A](protocol.md#appendix-a-blocks-in-the-tabane-format)).

The vectors of `vectors/block-rows.json` give rows read as records, records written as rows, and
what each refuses.

#### Rows of a snapshot

A row of a block of an import holds what a reader sees. A row of a snapshot
([protocol.md, section 13.1](protocol.md#131-snapshots)) holds a record whole: the record read from
it has the same summary ([protocol.md, section 8.11](protocol.md#811-the-summary-of-a-state)). It
has the key of its record, and its columns hold the values a reader sees, as those of any row. What
they do not hold is in two `value` columns and in cells only a row of a snapshot has. A row of a
block of an import that a snapshot shares ([protocol.md, section 13.1](protocol.md#shared-rows)) is
not such a row: it is read as a row of a block of an import is, with none of them.

The column `$otherFields` holds what no column of the row holds of its record, as an object of
these members; each is there when it holds something, and a row without any holds no value in the
column:

| Member | Value |
| --- | --- |
| `fields` | the fields no column holds, by name, as readers see them: a field that is none of the columns, a flag field that is not a boolean, and the shape field when the `shape` column cannot hold it (null, a value that is not a shape, a name that is not a string, keys no column holds, or a point of fewer than 2 or more than 4 values) |
| `shapes` | for a field of `fields` that holds a shape, by name: the shape as the summary of a state holds it |
| `absent` | the names of the flag fields the record does not hold, in the order of their UTF-8 bytes |

The record read from the row holds the fields of `fields` in place of what its columns give, with
the shapes of `shapes`, and does not hold the fields of `absent`.

The column `$elementDetails` holds, for the shape of the `shape` column when it is not as one whole
write made it, its elements in the order of the walk
([protocol.md, section 3.3](protocol.md#33-element-ids)), tombstones included. `k` is the place of
an element in that order, from 0. It is an object of four lists:

| Member | Value |
| --- | --- |
| `ids` | the ids of the elements, as runs `[count, writer, batchNumber, first]`: `count` ids of that writer and batch, numbered from `first` |
| `created` | `[k, serial]` for each element added after the shape was written whole: the serial of the write that added it, whose writer and batch are those of the id of the element |
| `notLive` | `[k, in, point, deleted]` for each element that is a tombstone or is under a list that is one, which is not live whether its record is live or not, and which a reader does not see: `in` is the `k` of its list (-1 for the root), `point` its point (null for a part), and `deleted` whether it is a tombstone itself |
| `revisions` | `[k, write]` for each element of `notLive` that has a revision of its own |

The elements a reader sees are those the columns give, in their order, at the places `notLive` does
not name.

The cells only a row of a snapshot has are `$element.<k>`, for an element a reader sees that has a
revision of its own (`k` in base 10, in a row with `$elementDetails`), and those an extension adds
([protocol.md, section 22](protocol.md#22-extensions)).

### 1.6 Axes

Every point of a shape has x and y. A shape may also have z, m or both: one more value per point
each, such as a height or a time. The member `axes` of a `shape` field names the key of its value
that says which of them the shape has, and what the values of each are measured from. A field of
figures that may have them:

```json
"geometry": { "type": "object", "merge": "shape", "points": "coordinates", "axes": "axes" }
```

A value of it with z, a line of three points whose second has no z:

```json
{
  "type": "LineString",
  "coordinates": [[0, 0, 12.5], [10, 0, null], [10, 5, 14]],
  "axes": { "z": "EXAMPLE:height" }
}
```

- The value of the key is an object of the key `z`, the key `m` or both, each a string of 1 or
  more characters. The string is the name of what the values of that axis are measured from: its
  standard name where there is one, else a name the product gives. What a name says is the
  product's to decide; the rules read none of them, only which keys there are
- A value without the key has x and y only: each of its points is `[x, y]`. A shape of x and y
  only holds nothing more, so it is not larger for the member
- A point of a value with the key has x, y, then z when the key has `z`, then m when it has `m`:
  exactly that many values. `{"z": ...}` takes `[x, y, z]`, `{"m": ...}` takes `[x, y, m]`, and
  `{"z": ..., "m": ...}` takes `[x, y, z, m]`. x and y are finite numbers. z and m are finite
  numbers, or null where the point has no value of the axis. A null at the end is written too:
  `[10, 0, null]`, never `[10, 0]`
- The key changes only with a whole write of the field (a `set`, or the value of a `create`), with
  the points that fit it. A product that gives a shape z, takes z away, or names anew what z is
  measured from writes the shape whole. A point of a vertex or a part is written against the key
  the shape holds when it is applied
- In a block, the key is one of the keys of the `others` column of the shape, and the axes of a
  row are the dimensions of its points ([section 1.5](#15-blocks))
- A field without `axes` has points of any number of finite numbers, of no null. A product whose
  points carry values of its own (a pressure at each point of a stroke, say) uses such a field

What a writer that writes them wrong gets:

- An operation whose points do not fit the axes of their shape is `invalid`, and its batch is
  skipped whole ([protocol.md, section 8.5](protocol.md#85-checks)). A `create`, a `set` or a
  `setMany` is checked against the key of the value it writes; a `vertexMove`, a
  `vertexInsert` or a `partInsert` against the key of the value its record holds
- They do not fit when a point has another number of values than its axes say (a point `[x, y]`
  in a shape of `{"z": ...}`), when x or y is null, when a point of a value without the key or of
  a field without `axes` holds null, or when the key is not an object of `z` and `m` with strings
  of 1 or more characters (`{}`, null, another key, an empty string). So a point of x and y alone
  written into a shape of z is refused, and never kept without its z
- A name written in place of another is not refused, since the rules do not read names: it
  changes what the numbers of the shape mean. A product checks the names it writes
- The check reads the operation and its record only, never the records it is under or any other
  record, so it gives the same answer wherever the record is placed

## 2. Merges

| Merge | Values | How concurrent writes meet |
| --- | --- | --- |
| `register` | one value | of two writes, the one the sequencer took later stays, whoever wrote them ([protocol.md, section 8.3](protocol.md#83-writes-of-one-target)) |
| `max` | a finite number | `max` only grows it, whoever writes it; a replace keeps the larger of the value before and the value of the version |
| `shape` | points in nested lists | point by point and part by part ([protocol.md, section 8.8](protocol.md#88-shapes)) |
| `text` | a string | character by character: characters added or deleted by two writers all stay ([protocol.md, section 8.12](protocol.md#812-texts)) |

A field merged as `text` is written character by character (`textInsert`, `textDelete`); a
`set` of it writes it whole and makes new characters.

## 3. What the rules read

- `parents`: whether a record may be made or moved under a parent (`parentKind`), and whether
  it is placed at all (`notPlaceable`)
- `type` and `nullable`: whether a value fits (`invalid`)
- `merge`: how a write of the field is applied: `max` to the `max` operation and to a replace,
  `shape` to the operations of shapes and to the elements a whole write makes, `points` to find
  the points in a value, `text` to the operations of texts and to the characters a whole write
  makes
- `axes`: which axes the points of a value have, to check the points an operation writes
  ([protocol.md, section 8.5](protocol.md#85-checks)). The rules read which of `z` and `m` there
  are, never the names
- `serverOnly`: whether a writer of a client may write it (`serverOnly`)

`bulk` is read by a sequencer that checks the small records only, to know which records it holds.

The containers and the cycles are not in the schema: every placed record is a container of the
records placed under it, and the rules refuse a place under the record itself or under a record
under it.

A rule that a table cannot say is not added to the core: the product checks it before it writes
a batch, or a later version of the schema adds a member for it.

## 4. An example

An app that draws figures in layers and groups. The settings of a document are one record that is
not placed; layers are at the root; groups are in layers or in groups; figures are in layers or in
groups. A figure has a geometry, merged point by point, a name, and attributes and styles of any
keys. A layer may be locked by a server for one person. (The kind is named `figure`, not `shape`,
which is the name of a merge.)

```json
{
  "name": "example.drawing",
  "version": "1.0",
  "coordinateSystem": "plane",
  "kinds": {
    "settings": {
      "parents": [],
      "fields": {
        "background": { "type": "string" },
        "counter.figure": { "type": "number", "merge": "max" }
      }
    },
    "layer": {
      "parents": ["$root"],
      "fields": {
        "name": { "type": "string", "merge": "text" },
        "visible": { "type": "boolean" },
        "opacity": { "type": "number" },
        "lockedBy": { "type": "string", "serverOnly": true }
      }
    },
    "group": {
      "parents": ["layer", "group"],
      "fields": {
        "name": { "type": "string", "merge": "text" }
      }
    },
    "figure": {
      "parents": ["layer", "group"],
      "bulk": true,
      "fields": {
        "geometry": { "type": "object", "merge": "shape", "points": "coordinates" },
        "name": { "type": "string", "merge": "text" }
      },
      "prefixes": {
        "p.": {},
        "s.": {}
      },
      "columns": {
        "geometry": {
          "type": "shape",
          "field": "geometry",
          "name": "type",
          "closedDepth": { "Polygon": 1, "MultiPolygon": 1 }
        },
        "style": { "type": "value", "prefix": "s." },
        "properties": { "type": "struct", "prefix": "p." }
      }
    }
  }
}
```

It is the schema of the test vectors (`vectors/schemas/drawing.json`). Its version 1.1
(`vectors/schemas/drawing-1.1.json`) adds a kind `note` under layers and a field `label` of
layers, each with `"addedIn": 1`.

- The points are on a plane, of a system the product names `plane`
- The geometry is an object such as `{"type": "Polygon", "coordinates": [[[0, 0], [10, 0], [0,
  10]]]}`: the points are under `coordinates`, and `type` is written with the whole value. A
  point is `{"type": "Point", "coordinates": [1, 2]}`, a shape of one point
- The rows of blocks are figures: the geometry in the column `geometry`, of the name under
  `type`; the style in the column `style`, an object of the fields `s.`; the attributes in the
  column `properties`, a column per key of the fields `p.`. A figure with a `name` cannot be a row
  of a block of an import (`name` is none of the columns). The lists of points of a `Polygon` and
  of a `MultiPolygon` are open in a record and closed in a row (`closedDepth`): a row holds each
  with its first point again at its end
- `counter.figure` is the number of the last figure named automatically: each writer writes the
  number it used with `max`, so numbers are not used twice by one writer, and a replace never
  makes them go down. The example has one kind that is named automatically, so it has one
  counter; a product that names records of several kinds or types keeps one such field for
  each (`counter.<kind>`), written only when a record is named
- The fixed records of a new document have ids of writer 0: the settings `0000000000000-0`, the
  first layer `0000000000000-1`. A server makes them in the first batch

[tabane-41-the-columns]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#41-the-columns
[tabane-42-shapes]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#42-shapes
[tabane-7-a-manifest]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#7-a-manifest
