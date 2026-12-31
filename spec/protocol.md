# Tsuzuri protocol 1.1.0

The version in the title of this document is the version of the protocol, of its [schema](schema.md)
and of its vectors, and none of them holds one of its own ([section
20](#20-versions-of-the-protocol)).

The key words "must", "must not", "should" and "may" are used in the sense of RFC 2119.

## 1. Overview

Tsuzuri keeps one document in sync between the replicas of many writers. A document is a set of
records; a record is an id, a kind and named fields. The protocol knows records and fields only.
What the records mean belongs to the product, which describes them in a schema
([schema.md](schema.md)): the kinds, the parents each kind may be placed under, and the type,
the merge and the writers of each field.

- A writer sends its changes in batches. A batch carries the serial the writer had seen when it
  made it
- A sequencer gives every batch of a document the next number of one serial, keeps it, and
  hands it to every replica of the document in that order
- Every replica applies the batches in the order of their serials with the rules of this
  protocol. The rules are a function of the state at the serial before the batch, of the batch
  and of the schema, and of nothing else, so every replica that applied the same serials holds
  the same state
- Of two writes of one target, the one the sequencer took later stays, whoever wrote them.
  Writes of different targets all stay
- A replica applies its own batches ahead, before they have their serials, over the state of
  the serials it applied
- A writer takes back a step of its own by writing back the values the step changed, as any
  other write ([section 10](#10-undo))
- The state at a serial can be written as a snapshot. A large set of records is added as one
  block (a file named by its content) and one batch that attaches it

A sequencer that does not know the rules is enough: it numbers, keeps and hands out batches,
and keeps snapshots as bytes it does not read. A sequencer may also check the small records with
the rules, to refuse early a batch they skip whole; it never holds the bulk records (the many
records of a product, such as the figures of a drawing), whose rules the replicas and the jobs
of the server apply. What a sequencer must do and its capabilities are listed in
[section 19](#19-requirements-and-capabilities).

An extension adds operations and rules that some products need; a sequencer names the extensions it
has among its capabilities ([section 22](#22-extensions)).

### 1.1 What this document does not define

- How a product draws or edits its records. The product gives the schema and makes the batches
- The layout of blocks. It is [Tabane](https://github.com/sakuzu/tabane), a format of rows
  written as blocks of columns; [Appendix A](#appendix-a-blocks-in-the-tabane-format) says what
  the protocol reads of it
- The meaning of credentials. The operator of a sequencer decides them
- Where a product keeps versions, comments, titles and permissions. They are outside the
  document
- The operations and rules of an extension. Each extension is a document of its own
  ([section 22](#22-extensions))

## 2. Terms

This section is the glossary of the protocol: the document and the names of its implementations
use these words, each for one thing, and no abbreviation of them.

- Document: the records kept in sync together, named by a document id
- Record: one element of a document: an id, a kind, fields, and for most kinds a place
- Kind: the name of the type of a record, which the schema of the product describes
- Field: a named value of a record
- Place: the parent of a record and its key among the children of the parent
- Key: a fraction between 0 and 1 in base 62 that orders the children of a parent
  ([section 5.2](#52-places-and-the-order-of-children))
- Shape: the value of a field merged point by point: points in nested lists
- Element: a point or a list of a shape, with an element id. A point is a vertex; a list below
  the root (a ring, a hole, a part of a multi-part shape) is a part
- Text: the value of a field merged character by character: a string
- Character: one Unicode code point of a text, with a character id. A deleted character stays
  as a tombstone
- Writer: what sends batches: an instance of a client, or a role of a server. A writer has a
  writer id ([section 3.1](#31-writer-ids))
- Previous writers: the writer ids an instance had before the one it writes under now, which the
  batches it made again under the new one name
- Batch: the unit a writer sends: a list of operations applied together
- Batch number: the number a writer gives its batch
- Purpose: what a batch is for (an edit, an undo, an import); it does not change how the batch
  is applied
- Operation: one change of a batch, named by its type
- Selection: the records an operation of many records names
  ([section 7.6](#76-many-records)): runs of the rows of attaches, and the ids of other records
- Condition: what a restore requires of its target: that the delete it takes back is still the
  revision of the tombstone
- Serial: the number a sequencer gives a batch: 1 for the first batch of a document, but for one an
  extension starts later ([section 22](#22-extensions)), then one more for each batch
- Seen serial: the last serial the writer had applied when it made the batch. It does not decide
  which of two writes of one target stays
- Sequencer: what gives the serials, keeps the batches and hands them out
- Replica: the state a writer holds of a document
- Waiting batch: a batch of the writer of a replica that has no serial yet
- Local store: where a replica keeps its waiting batches across reloads
- Target: what an operation writes: a field of a record, the place of a record, the tombstone of
  a record, the state of an attach, an element of a shape, or a character of a text
- Revision: for a target, the serial, the writer and the batch number of the write that last
  changed it
- Tombstone: a deleted record, element or character, kept with its fields. A write of something
  that is not live keeps its value in the tombstone and does not bring it back; a move of it is
  skipped
- Live: a record that is not a tombstone, is not a row of a detached attach, and whose parents
  are live; an element of a shape of a live record that is not a tombstone and is under no list
  that is one
- Step: what one undo takes back: one batch, or the batches joined into it
  ([section 10](#10-undo))
- Previous value: the value a target had before a step, which an undo writes back
  ([section 10](#10-undo))
- Block: rows whose content never changes, named by the SHA-256 of its content (its bytes once
  the parts of its file are decompressed, without the caches of the file)
- Cache: bytes a product keeps in the file of a block after a page, so as not to make them again
  from its rows; the name of the block leaves them out
- Row: a record as a block holds it
- Attach: the records one `attach` adds of a run of the rows of a block, named by the id of its
  first record, the name of the attach ([section 7.2](#72-blocks)). One block may have many
  attaches, of the same rows or of others
- Page: a run of rows of a block held as columns
- Snapshot: the whole state of a document at a serial
- Manifest: the list of the blocks of a snapshot, with what each holds
- Shared row: a row of an attach that a snapshot names in its manifest instead of holding it in a
  block of its own: a replica reads it from the block of the attach
  ([section 13.1](#shared-rows))
- Digest: a SHA-256 in hex. The digest of a block is its name, the SHA-256 of its content, as
  Tabane calls it ([Appendix A](#appendix-a-blocks-in-the-tabane-format)). The digest of a batch
  ([section 6.1](#61-a-batch-as-its-writer-sends-it)) and of a state
  ([section 8.11](#811-the-summary-of-a-state)) are those of their canonical bytes. The summary
  digests of a block and of a snapshot ([section 13.1](#131-snapshots)) are those of the summaries
  of their records: they compare states and never name a block
- Log: the batches a sequencer took and still keeps ([section 15](#15-the-log)), each with its
  serial and what it added
- Message: one unit sent on a connection, named by its type
- Member: a named value of a message, of a batch, of an operation or of a condition
- Readable form: members named by their names and ids as text: the form of the API, the tools
  and JSON
- Compact form: members named by their numbers and ids as numbers: the form on a connection and
  in the log ([section 11.8](#118-the-compact-form))
- Capability: an optional feature of a sequencer, named in `hello` and `welcome`
- Presence: what a writer shows the others while it works: named values, passed on and never written
  to the log
- Drag: a move a writer is making, shown to the others while it lasts and written as one batch when
  it ends; it stops no one. What a writer is dragging is in its presence
  ([section 16](#16-presence))
- Reference: a value that names a record of the document by its id

The document does not use these words: frame (for what a block holds: a block has parts), group
of rows (page), feature (capability), node (element), ack (`accepted`), op (operation), the
kind of a batch (its purpose).

Some of its words have other senses in other parts of a system. In this protocol:

- `created` and `deleted` are what made a row and its deleted flag, and `created` of
  `$elementDetails` the writes that added elements ([schema.md, section
  1.5](schema.md#rows-of-a-snapshot)), not lists of the ids of records created or deleted by a
  change
- No record or element is hidden: what a reader does not see of the document is not live. A
  product may name a column `hidden`, of a field every replica holds; what one replica hides for
  itself only is not in the document. What a sequencer hides of a presence
  ([section 16](#16-presence)) is not in the document either
- A version is that of the protocol or of a schema (`MAJOR.MINOR`), or a version of a document, a
  mark on a serial ([section 14](#14-versions)), never a number that goes up at every change: that
  is a serial or a revision
- A part of a shape is a list below its root ([section 3.3](#33-element-ids)), and a part of the
  file of a block is that of Tabane ([Appendix A](#appendix-a-blocks-in-the-tabane-format)).
  Neither is one of the pieces of a large write
- A point is the values of a vertex, x, y and those of the axes of its shape, as `at` gives them;
  a library that draws shapes may call the same values a position

## 3. Identifiers

### 3.1 Writer ids

A writer id is a 64-bit number, written as 13 characters of Crockford's base 32
(`0123456789ABCDEFGHJKMNPQRSTVWXYZ`, most significant first). The first character carries the
top 4 bits, so it is `0` to `F`.

- A client makes its writer id on its own: 63 random bits with the top bit clear, never 0
- A writer id whose top bit is set (first character `8` to `F`) is a writer of a server. The
  sequencer hands these out to the roles of servers (the jobs, the interfaces that write for
  people). A sequencer must refuse a batch of a client that names such a writer
- Writer 0 (`0000000000000`) never sends a batch. Its range names the records whose ids the
  product fixes, numbered from 0, which a server makes in the first batch of a document. A
  product that has a record of settings and a first container gives them `0000000000000-0` and
  `0000000000000-1`
- Writer `FZZZZZZZZZZZZ` (2^64 - 1) is handed out by no sequencer. It is the origin of the
  neutral ids the rows of every block of an import hold, numbered from 1, which no reader uses
  ([Appendix A](#appendix-a-blocks-in-the-tabane-format)). It is neither writer 0 nor a writer of
  a client, so those ids are never taken for the ids writer 0 or a client gives
- A writer of a client is one instance of the client, which keeps its writer id across
  reconnections; a new instance makes a new one. An instance that opens as a copy of another
  (which may start with the writer id of the first) checks, when it opens, whether another live
  instance holds its writer id; when one does, it makes a new writer id, with no previous writers
  and an empty history ([section 10.1](#101-steps)). An instance is a writer of its own, so it
  never undoes the steps of the other
- An instance is of one user. Once a connection of a verified user carried its batches, it opens
  no connection as another user, nor as no verified user: the product makes a new instance. The
  writer ids of an instance belong to its user ([section 11.5](#115-taking-a-batch)), so its
  batches would name in `previousWriters` the writers of another, and be refused for good

### 3.2 Record ids

A record id is the writer id, `-`, and the number the writer gave the record, in base 32 without
leading zeros: `1AAAAAAAAAAAA-1A`. Each writer numbers its records from 1 and never uses a number
twice, so ids made apart never collide, offline included.

- A client makes records with ids of its own writer only. A writer of a server may make any id
- A record moved in from another system may keep the id it had there, as an opaque string of
  1 to 256 characters (Unicode code points). An opaque id does not start with `$`, which belongs to
  the protocol, and must not have the form of a record id of this section with
  anything wrong in it (13 base-32 characters and `-` followed by something that is not a
  number in base 32). Opaque ids are made by servers only
- A value that refers to a record (an attribute, a link) is a reference
  ([section 4](#4-values)) to its id, never the text of the id

### 3.3 Element ids

The elements of a shape field ([section 5.4](#54-shapes)) have element ids: the writer id, the
number of the batch of the writer that made the element, and the number of the element in that
batch, each number in base 32: `1AAAAAAAAAAAA-3-0`. An element id is unique within its field of
its record.

- The elements a whole write of the field makes (a `create`, a `set`, a row of a block) are
  numbered from 0 in the order of a walk that visits a part before the elements in it. Their
  ids are the ids of that write and are not stored
- The rows of an attach use the writer of the attach and the batch number 0, whatever its block
  holds ([section 7.2](#72-blocks))
- An element added by `vertexInsert` or `partInsert` has the id the operation names, of the
  writer and the batch of the operation; the elements inside an added part take the numbers
  that follow it
- A batch that writes a whole shape and adds elements to the same field takes the first numbers
  for the whole write

The characters of a text field ([section 5.6](#56-texts)) have ids of the same form: the writer id,
the batch number and the number of the character in that batch. The characters a whole write of the
field makes (a `create`, a `set`, a row of a block) are numbered from 0 in the order of the string,
and their ids are not stored. The characters of a text of a row of a block have the ids of the write
the row says made the field whole, as the elements of its shape do ([schema.md, section
1.5](schema.md#15-blocks)). A `textInsert` names the id of its first character; the others take the
numbers that follow. A character id is known before its batch has a serial, so a writer can name its
own characters before they are confirmed, offline included.

The two numbers of an element id or a character id (the batch number and the number in the batch)
are at most 2^53 - 1: a string with a larger number is not such an id. A `vertexInsert`,
`partInsert` or `textInsert` whose new elements or characters would take a number over 2^53 - 1 is
malformed (`invalid`, [Appendix B](#appendix-b-the-order-of-the-checks)).

### 3.4 Batch numbers and document ids

- Each writer numbers its batches from 1, one more for each batch it makes. A number is never
  used for two different batches. A batch the writer drops before sending leaves its number
  unused
- A document id is a UUID. A client may make one offline

## 4. Values

The values of records and their fields are the values of [Tabane][tabane-2-values]: their kinds
and when two are the same value ([section 2.1][tabane-21-the-values]), their canonical bytes
([section 2.2][tabane-22-canonical-bytes]) and their JSON form ([section
2.3][tabane-23-the-json-form-of-values]), with their test vectors (`vectors/values.json` of that
repository). A value goes from a record to a row of a block and back unchanged.

The value of a field nests at most 24 deep: that many arrays and objects, one in the other, the
outermost counting as 1. The object that holds the points of a shape, and the lists of the points
down to a point, which is an array too, count as any other. A message, a batch and the summary of a
state hold the value within arrays and objects of their own, and all of them together nest no deeper
than a value of Tabane may, 32. A deeper value does not fit its field: an operation that writes it,
or adds the element that makes it, is malformed (`invalid`, [section 8.5](#85-checks)), and a row of
a block that holds it does not read as a record, nor is a record that holds it written as one
([schema.md, section 1.5](schema.md#15-blocks)). The value of a member of a presence ([section
16](#16-presence)) nests at most 24 deep too.

A reference names a record of the document by its id ([section 3.2](#32-record-ids)). It stays a
value when the record is deleted or is not there, and a writer that makes ids again rewrites it
([section 11.5](#115-taking-a-batch)).

## 5. Records

### 5.1 A record

- `id`: its record id, never changed
- `kind`: a name of 1 or more characters not starting with `$`, never changed
- Fields: a value for each name. Names are 1 to 256 characters (Unicode code points) and do not
  start with `$`, which belongs to the protocol
- Place: its parent and its key among the children of the parent, for a kind that is placed
- Tombstone: whether it was deleted
- Its revisions ([section 5.5](#55-revisions))

A kind the schema does not name is kept and synced like any other: a replica never drops what
it does not understand.

### 5.2 Places and the order of children

A placed record has one place: a parent (a record id, or null for the root of the document) and
a key. The children of a parent are in the order of their keys, then of the UTF-8 bytes of their
ids. There is one mechanism of order: a product that orders layers, the elements of a stack or
the members of a group does it with places.

A key is a fraction between 0 and 1 written after the point in base 62: a string of the digits
`0-9A-Za-z` of 1 to 1024 characters that does not end with `0`. Keys compare by their bytes
(the digits are in the order of their ASCII codes). Between two keys there is always another,
so a record can be put anywhere without writing any other.

A row of a block of an import has no key of its own: row `i` of an attach at key `K` has the key `K`
followed by the suffix of `i`, as the rows of a block follow its stem in Tabane ([Tabane, section
3.1][tabane-31-ids-and-keys]). `i` is the number of the row in its attach, from 0, whichever row of
the block it is ([section 7.2](#72-blocks)). The stem the block holds is not read ([Appendix
A](#appendix-a-blocks-in-the-tabane-format)). The suffix is one digit for the number of digits of
`i` in base 61, then those digits, written with `1` to `z` for 0 to 60. The suffix never holds a `0`
and grows with `i`, so the rows keep the order of the block and a key can be made between two of
them. The vectors of `vectors/keys.json` give suffixes.

A row of a block of a snapshot has the key of its record, which may follow no stem
([section 13.1](#131-snapshots)).

Records that one operation adds together (a paste of many records) should take keys that share
a stem and follow it with suffixes, so that two such runs added at the same place by two writers
do not interleave.

### 5.3 Containers

A record is live when it is not a tombstone, is not a row of a detached attach, and its parent,
the parent of its parent and so on to the root are live. Deleting a container deletes everything
under it with one write, and restoring it brings everything back as it was, with what was
written in it meanwhile, where it was: a move of what is not live is not kept
([section 8.5](#85-checks)).

### 5.4 Shapes

A field the schema merges as `shape` holds points in nested lists, merged point by point. Its
value, as every reader sees it, is nested arrays: in a field without axes, a point is a non-empty
array of finite numbers (any number of dimensions), and a list is an array of points or of lists.
When the schema names a key (`points`), the value is an object whose key holds the nested arrays,
and the other keys of the object are written with the whole value.

When the schema also names the key of the axes of the field (`axes`,
[schema.md, section 1.6](schema.md#16-axes)), a point is x, y and one value per axis the key of
the value names, in the order z, m: exactly that many. x and y are finite numbers; z and m are
finite numbers, or null where the point has no value of the axis, a null at the end written too.
A value without the key has x and y only. The key changes only with a whole write of the field,
together with its points. The rules read which axes there are and where a point holds null,
never what the axes are measured from.

- The root is a list, or a single point (a shape of one point)
- Every point and every list below the root is an element and has an element id
  ([section 3.3](#33-element-ids)); so has a root point. A point is a vertex, a list below the
  root is a part (a ring, a hole, a part of a multi-part shape). The operations on them are
  named after them (`vertexMove`, `partInsert`)
- The elements of one list are all vertices or all parts
- A field that holds null holds no shape: every operation on its vertices or parts is `missing`, an
  insert at the root that names no element too ([section 8.8](#88-shapes))
- A deleted element stays as a tombstone, so that an element added after or before it keeps its
  place and every replica agrees where it goes. A tombstone is left out of the value readers see
- A whole write of the field makes new elements and keeps none of the elements before it
  ([section 8.8](#88-shapes))
- Writers who change different elements of one shape all keep what they did

### 5.5 Revisions

Every target has a revision: the serial, the writer and the batch number of the write that
last changed it.

- A target that was not written after its record was made was last written by what made the
  record (its `create`, or its `attach`), unless the document was replaced since,
  in which case by the `replace`
- An element of a shape that was not written after it was made was last written by what made
  it: the whole write of the field, or the operation that added it
- The revision of a whole shape field is the latest of the write of the field and the writes
  of all its elements

A replica keeps the revisions of what was written after its record was made, and must keep
them for as long as the record exists. The revisions do not decide which of two writes stays
([section 8.3](#83-writes-of-one-target)); a restore reads them ([section 8.4](#84-conditions)), they
are part of the summary of a state ([section 8.11](#811-the-summary-of-a-state)), and they tell
who last changed a target. A replica may hold them in any form that gives the same answers: the
targets one operation of many records or one attach wrote may be held as one entry for the whole
selection or attach, so that a write of 200,000 records does not hold 200,000 entries. What they
take counts in the memory a product gives the replica. A row of a snapshot holds them in the
revisions of its cells, and the revisions of the elements a reader does not see in a column
([schema.md, section 1.5](schema.md#rows-of-a-snapshot)); the manifest holds those of a shared row
([section 13.1](#shared-rows)).

### 5.6 Texts

A field the schema merges as `text` holds a string, merged character by character. Its value,
as every reader sees it, is the string of its live characters.

- A character is a Unicode code point; a pair of surrogates is one character
- Every character has a character id ([section 3.3](#33-element-ids)). Only a field written
  character by character keeps a table of its ids; a field written whole has the ids of that
  write, which are not stored
- A deleted character stays as a tombstone, so that a character added after or before it keeps
  its place
- Writers who insert and delete different characters all keep what they did: two writers who
  add characters at two places of one text keep both

## 6. Batches

### 6.1 A batch as its writer sends it

| Member | Value |
| --- | --- |
| `writer` | the writer id, not that of writer 0, which writes no batch |
| `batchNumber` | the batch number: the number of the batch among the batches of the writer, 1 or more |
| `seen` | the last serial the writer had applied when it made the batch (0 for none) |
| `purpose` | what the batch is for: `edit`, `undo`, `redo`, `import`, `setup` or `job` (a product may add others) |
| `operations` | the operations, applied in their order |
| `previousWriters` | optional: the writer ids the instance had before `writer`. Once an instance has a new writer id after `writerInUse`, every batch it sends holds them all, made again or new ([section 11.5](#115-taking-a-batch)); after `collision`, or when a copied instance makes one on opening ([section 3.1](#31-writer-ids)), it holds none. A non-empty list of writer ids of clients, each once, not `writer` |
| `time` | optional: the time the writer claims it made the batch (milliseconds since 1970) |

An operation nests at most 28 deep: that many arrays and objects, one in the other, the operation
itself counting as 1. `batches` ([section 11.4](#114-messages)) holds an operation within four of its
own, and all of them together nest no deeper than a value of Tabane may, 32. A deeper operation
breaks the form of the batch, whatever it would do: kept, it could never be sent to a replica.

The purpose does not change how the batch is applied. It tells the history of a writer (only
`edit`, `undo`, `redo` and `import` are put back), and it tells readers who made a version what
it is (a batch that sets a document up, a job of a server).

Every batch is applied in the order of its serial ([section 8.3](#83-writes-of-one-target)). The
rules of this document read the seen serial and the previous writers for their form only; an
extension may decide by what they tell of what the writer had seen
([section 22](#22-extensions)). The previous writers also tell the readers of the log that the
batches of one instance made under two writer ids are of one instance.

The digest of a batch is the SHA-256 of the canonical bytes of the object of its members `writer`,
`batchNumber`, `seen`, `purpose` and `operations`, and of `previousWriters` and the members an extension
adds to a batch when it has them, in the readable form (not the compact form of
[section 11.8](#118-the-compact-form)).

### 6.2 A batch with its serial

The sequencer adds to a batch, and keeps with it:

- `serial`: the serial
- `acceptedAt`: the time it took the batch
- `user`: who wrote it, as the operator of the sequencer knows them, and whether that was
  verified (`verified: true`) or only claimed
- `route`: how it came (a client, an interface of a server, a job)
- `token`: the id of the token the writer used, when there was one
- `decision`: what the permissions allowed

Only `serial` changes how a batch is applied. The others are kept for attribution and audit. An
extension may add members the sequencer stamps when it takes a batch
([section 22](#22-extensions)).

## 7. Operations

An operation is an object whose member `type` names it, with the members its table gives. Each
operation names its target. The restores carry a condition in the member
`condition` ([section 8.4](#84-conditions)); no other operation takes one.

A member that is null is there: it is not one left out. An optional member its table gives no null
for is left out when it is not used, and is malformed (`invalid`) when it is null. The `place` of a
kind that is not placed is the one exception: null or not, it is `notPlaceable`
([section 8.5](#85-checks)).

### 7.1 Records

| Operation | Members | Target |
| --- | --- | --- |
| `create` | `id`, `kind`, `place` (for a placed kind), `fields` (optional) | the record |
| `set` | `id`, `field`, `value` (absent to take the field away; null is a value) | the field |
| `place` | `id`, `parent`, `key` | the place |
| `delete` | `id` | the tombstone |
| `restore` | `id`, `condition` (required) | the tombstone |
| `max` | `id`, `field`, `value` (a finite number) | the field |

A `set` of a shape field writes it whole: it makes new elements, and keeps none of those before
it. A `set` of a text field writes it whole: it makes new characters, and keeps none of those
before it. A writer should write a small change of a shape or a text with
the operations of its elements or characters, and a whole write only to put another value in its
place, so that what other writers change in it meanwhile stays.

The operations of a batch are applied in their order ([section 8.2](#82-one-operation)), and a
move (`place`) is applied only when the record and its new parent are live
([section 8.5](#85-checks)). So a writer writes the operations that make and bring back (`create`,
`restore`, `restoreMany`, `attach`) first, the moves and the writes of values next, and the
operations that delete (`delete`, `deleteMany`, `detach`) last, and of the records it brings
back, a parent before its children: a move out of a container the same batch deletes before it,
or into one it brings back after it, would be skipped. A writer does not move a record into a
container it sees deleted.

### 7.2 Blocks

| Operation | Members | Target |
| --- | --- | --- |
| `attach` | `block`, `kind`, `writer`, `first`, `count`, `row` (optional), `parent`, `key` | the state of the attach |
| `detach` | `attach` | the state of the attach |

`attach` adds `count` rows of the block named `block`, from its row `row`, as records of `kind`
under `parent`. The rows of a block are numbered from 0, and `row` is 0 when it is absent. Row `i`
of the attach, `i` from 0 to `count - 1`, is row `row + i` of the block, and has the id of `writer`
with the number `first + i` and the key of its row ([section
5.2](#52-places-and-the-order-of-children)). `row` is an integer of 0 or more, and `row + count` is
at most 2^53 - 1. A writer leaves `row` out when it is 0, and a reader takes a `row` of 0 as an
absent one. The records it adds are its attach, named by the id of its first record, `writer`, `-`
and `first` in base 32 ([section 3.2](#32-record-ids)): the name of the attach. The ids and the keys
of the rows, the name of the attach and the numbers of its rows in a selection ([section
7.6](#76-many-records)) are those of `i`, and do not depend on `row`. `detach` names an attach by
its name in `attach`, a record id of a writer and never an opaque id; a selection names the rows of
an attach by it ([section 7.6](#76-many-records)). The fields of the attach are enough to decide
everything but the values of the rows: a replica that does not read the rows of a block applies the
same rules to everything else.

A block of an import holds the values of its rows only: the ids, the parent and the stem it holds
are neutral values that no reader uses, the same in every block of an import, and it holds no write
that made its rows, no deleted flag and no revision ([Appendix
A](#appendix-a-blocks-in-the-tabane-format)). The attach gives its rows their ids and their place.
So one block may be attached any number of times, in one document under the names of many attaches
and in many documents, each attach with its own ids and place. And many attaches may share the rows
of one block, each a run of them under a parent of its own: the records of many small containers
come in as few blocks ([section 18](#18-imports)). Two attaches may take the same rows of a block,
and a row of a block may be of no attach.

An attach does not depend on what its block holds beyond the values of its rows: the ids, the kind,
the place and the number of the records are those of the attach. Record `i` holds the fields of row
`row + i` of the block when the block has that row and the row reads as a record of `kind`
([schema.md, section 1.5](schema.md#15-blocks)); otherwise it holds no field. A row before `row`, or
after the last the attach counts, is not read for the attach. So every replica makes the same
records of a block that holds fewer rows than `row + count`, or rows that do not read as records of
`kind`, and a sequencer with a store of blocks refuses an attach of a block that is not of an
import, holds fewer rows than `row + count`, or holds columns its kind does not have, before it
takes its batch ([section 11.5](#115-taking-a-batch)).

### 7.3 Shapes

| Operation | Members | Target |
| --- | --- | --- |
| `vertexMove` | `id`, `field`, `element`, `at` (the new point) | the vertex |
| `vertexInsert` | `id`, `field`, `in` (a part; the root when absent), `after` or `before` (an element of the list; at the start of the list when neither), `element` (the new id), `at` | the new vertex |
| `vertexDelete` | `id`, `field`, `element` | the vertex |
| `partInsert` | `id`, `field`, `in`, `after` or `before`, `element`, `value` (a list of points or of lists) | the new part |
| `partDelete` | `id`, `field`, `element` | the part |
| `vertexRestore` | `id`, `field`, `element`, `condition` (required) | the vertex |
| `partRestore` | `id`, `field`, `element`, `condition` (required) | the part |

`after` puts the new element right after an element of the list, `before` right before one; an
insert names one of them at most. A writer names an element whenever the list it adds to holds
one, a tombstone included: the element before the new one with `after`, else the first element
of the list with `before`. An insert that names neither goes at the start of its list, and at the
root it is applied only when the root holds no element ([section 8.8](#88-shapes)). So a writer
that sees no element at the root of a shape, not even a tombstone, writes the point or the part
it adds as a whole write of the field: it puts a shape with points in the place of one without,
and meets a whole write of another writer as any write of the field does
([section 8.3](#83-writes-of-one-target)).

A move writes the absolute position, so moving a vertex and taking the move back never adds
rounding. A restore brings a tombstone back with its id and its place, as `restore` does a record:
an element another writer added after or before it meanwhile stays after or before it.

A move, a rotation or a scaling of whole shapes is written as the points it gives: a whole write
of each shape, or the moves of its vertices. An extension may write it as one operation instead
([section 22](#22-extensions)).

### 7.4 The document

| Operation | Members | Target |
| --- | --- | --- |
| `replace` | `snapshot` (the name of a snapshot) | everything |
| `migrate` | `snapshot` (the name of a snapshot), `schema` (`{name, version}`: the name of the schema of the document and a new major version) | everything |

Only a writer of a server replaces a document (a restore of a version) or migrates it.

`migrate` moves a document to a new major version of its schema
([schema.md, section 1.4](schema.md#14-versions)) under the same document id, so that its ids,
its versions, its log and its blocks stay those of one document. Every product moves its
documents so; each document moves when its product chooses. The sequencer takes no batch
meanwhile (`maintenance`): a job of a server makes the snapshot of the state at the serial before
the batch, with the records changed to the new major version as the product says (the rules know
nothing of it) and the revisions the state holds, and writes one batch of one `migrate`.

- Applied, it puts the state of its snapshot in the place of the state. Unlike a `replace`
  ([section 8.9](#89-replace)), every target keeps the revision the snapshot holds and the
  `migrate` is the revision of nothing, so a condition written before it holds as it did
- The batches after it are read with the new major version. The sequencer keeps the major
  version of the schema of each document, and closes a replica of another one with `schema`
  ([section 11.4](#114-messages)); its waiting batches are kept for its writer
  ([section 17](#17-offline)). A replica of the major version before applies no batch from the
  `migrate` on
- A replica of the new major version opens from that snapshot or a later one
  ([section 12](#12-catching-up))
- The snapshot may share rows, as any ([section 13.1](#shared-rows)). A row is shared in it only
  when its record, changed to the new major version, is the one a replica of that version reads from
  the block of its attach. So the job decides it again for every row, those the snapshot before
  shared included, and checks the rows of the snapshot as a replica that opens it does, before it
  writes the batch

### 7.5 Texts

| Operation | Members | Target |
| --- | --- | --- |
| `textInsert` | `id`, `field`, `after` or `before` (a character; at the start of the text when neither), `character` (the id of the first new character), `text` (a non-empty string) | the new characters |
| `textDelete` | `id`, `field`, `characters` (character ids) | the characters |
| `textRestore` | `id`, `field`, `characters`, `condition` (required) | the characters |

`after` puts the new characters right after a character, `before` right before one; an insert
names one of them at most. A writer names a character whenever the text it adds to holds one, a
tombstone included: the character before the new ones with `after`, else the first character
with `before`. An insert that names neither goes at the start, and a writer writes it only when
the text it sees holds no character. A restore brings characters back from their tombstones with
their ids and their places.

### 7.6 Many records

An operation of many records changes the records of its selection in one operation, whatever
their number.

| Operation | Members | Target |
| --- | --- | --- |
| `setMany` | `selection`, `field`, `value` (absent to take the field away; null is a value) | the field of each record |
| `deleteMany` | `selection` | the tombstone of each record |
| `restoreMany` | `selection`, `condition` (required) | the tombstone of each record |

- `selection` is `{rows, ids}`; each may be left out, and then names no record. `rows` names the
  rows of attaches: a list of `[attach, list]`, where `attach` is the name of an attach
  ([section 7.2](#72-blocks)) and the list holds row numbers and runs of rows as
  `[first, count]`. `ids` names the other records.
  In the compact form ([section 11.8](#118-the-compact-form)) a run of rows takes a few bytes
  whatever its count, a row picked one by one one or two bytes when the rows are close in number,
  and an id of the current form two or three: 200,000 rows picked at random out of 1,000,000 take
  about 200 kilobytes, and 200,000 ids of one writer about 400
- The records of a selection are in its order: its rows in the order of `rows`, then its ids in
  the order of `ids`. A record it names twice, as a row and by its id or twice over, is in it once,
  where it is first named
- An entry of `rows` whose list is empty names no record, whatever its attach: the attach is not
  looked up, and one that is not there is not `missing`
- A row is a record only when its attach holds it: a name of no attach of the document, and a
  row number its attach does not count (its `count` or more), name a record that is not there, as
  an id of no record does (`missing`, [Appendix B](#appendix-b-the-order-of-the-checks))
- `setMany` writes one value to `field` of every record of its selection, as a `set` of each
  ([section 7.1](#71-records)): a value of a shape or a text field is a whole write of the field of
  each, which keeps none of the elements or characters before it
- `deleteMany` deletes every record of its selection, as a `delete` of each
  ([section 7.1](#71-records)), and `restoreMany` brings back every record of its selection whose
  tombstone has as its revision the delete its condition names, as a `restore` of each with that
  condition. So a writer deletes many records, and takes the delete back, in one operation
  whatever their number ([section 8.13](#813-many-records))
- A record of the selection of a `setMany` that is no longer live gets what it gives in its
  tombstone ([section 8.5](#85-checks)); a writer does not name a record that it sees deleted, nor
  one it sees live in a `restoreMany`, and a record made after the selection is not in it

## 8. The rules

### 8.1 Order

A replica starts from the empty state, or from a snapshot, and applies the batches in the order
of their serials, each once. The serial of the state is the serial of the last batch applied.
A batch is applied even when it is skipped, so the serial moves on.

### 8.2 One operation

The operations of a batch are applied in their order; each sees what the ones before it did.
For each operation:

1. Its form is checked: a malformed operation (a missing or ill-typed member, a name of the
   protocol, a condition on an operation that takes none, an insert that names both `after` and
   `before`) is `invalid`; an operation of a type this version does not define is `unsupported`.
   Three are checked later, after the record is looked up, where the order of the checks says
   ([Appendix B](#appendix-b-the-order-of-the-checks)): whether the value of a `set`, a `setMany` or
   a `max` fits its field, the form of a place, and the `element` an operation looks up in a shape.
   So a `place` whose key is malformed, on a record that is not there, is `missing`. The values of a
   `create` are checked against their fields before its id is looked up, and that the value of a
   `max` is a finite number before the record is. The form of a point is a non-empty array of finite
   numbers and nulls, so a point that holds a NaN or an infinity is malformed: whether a point fits
   the axes of its shape is a check ([section 8.5](#85-checks))
2. Its checks are made ([section 8.5](#85-checks)). The elements and characters it names are
   looked up before the other checks of them: one the field does not have skips the operation
   alone ([section 8.8](#88-shapes))
3. Its condition is checked when it has one ([section 8.4](#84-conditions))
4. Its effect is applied, and the revision of its target becomes this write. On something that
   is not live, the effect is kept in the tombstone; a move of what is not live, or to a parent
   that is not live, is skipped alone (`notLive`, [section 8.5](#85-checks))

### 8.3 Writes of one target

The batches are applied in the order of their serials, each once, so of two writes of one target
the one the sequencer took later stays. It does not matter who wrote them, whether either writer
saw the other's write, or what time either claims: the clocks of the writers decide nothing, and
neither does the seen serial. A write written offline arrives when its writer connects again, and
stays over what others wrote meanwhile ([section 17](#17-offline)); a write of an element or a
character that a whole write or a replace took away meanwhile is `missing`
([section 8.8](#88-shapes)).

- A write of the value the target holds changes nothing: its status is `unchanged`, and the
  revision stays as it was
- Writes of different targets all stay: two fields of one record, two keys of its attributes, two
  vertices of one shape, two characters of one text
- `create`, `vertexInsert`, `partInsert` and `textInsert` make something new and meet nothing
- `max` only grows a number, whatever the order of the writes
- `delete` of a record does not meet the writes of the fields of the record: it is applied. A
  write of the record that comes after it is kept in the tombstone and does not bring the record
  back ([section 8.5](#85-checks)); only a `restore` does
- A move (`place`) stays only when the record and its new parent are live when it is applied: a
  move that comes after a delete of either, or of a container above either, is skipped
  (`notLive`, [section 8.5](#85-checks)), however late it comes
- A whole write of a shape or a text meets the writes of its elements or characters as described
  in [section 8.8](#88-shapes) and [section 8.12](#812-texts)

No write loses: an operation is applied, changes nothing, is kept in a tombstone, or is skipped
for a reason of [section 8.5](#85-checks), because its condition does not hold, because it names
an element or a character the field does not have, or because it moves what is not live or to
where is not. Only the operation is skipped; the others of its batch are applied, unless a check
skips the batch whole.
Two instances of one person are two writers, and a batch made again under a new writer id is
applied in the order of its serial as any other.

### 8.4 Conditions

A restore takes back a delete, and carries a condition that names it:

- `{"revision": {"writer": w, "batchNumber": n}}`, where `w` is a writer id and `n` is 1 or more:
  holds when the revision of the tombstone was made by batch `n` of writer `w`. It names a batch,
  not a serial, so a writer can write it before its batch has a serial, offline included

`restore`, `vertexRestore`, `partRestore`, `textRestore` and `restoreMany` must carry a
condition, and no other operation may. So a tombstone comes back only when the delete it names
is still its revision.

When a condition does not hold, the operation is skipped with the status `conditionFailed`. When one
of the checks of an operation with a condition fails, the operation is skipped alone, with that
reason as its status, and the rest of the batch is applied. Two reasons are not so: `invalid`, for
whatever it is given and not for the form of the operation only (a `partRestore` that names a
vertex, a field that is no shape), and `unsupported` skip the batch whole, as they do for any
operation ([section 8.5](#85-checks)).
The condition of a `textRestore` is checked character by character
([section 8.12](#812-texts)), and that of a `restoreMany` record by record
([section 8.13](#813-many-records)).

### 8.5 Checks

An operation without a condition whose check fails, and one with a condition that is `invalid` or
`unsupported` ([section 8.4](#84-conditions)), skip their whole batch: nothing of the batch
is applied, and the result names the reason and the operation. So a batch that deletes two
records and makes one out of them never deletes them without making it.

| Reason | When |
| --- | --- |
| `invalid` | the operation is malformed; a client makes a record or a new attach in another writer's range; a new attach whose `first` is 0; a whole write does not fit its field, by its type or by how deep it nests ([section 4](#4-values)); an element added would make the value of its field nest too deep; a point does not fit the axes of its shape ([section 5.4](#54-shapes)); an element of the wrong kind is added to a list; an attach of the name of a detached attach has another `block`, `kind`, `writer`, `first`, `count`, `row`, `parent` or `key`; a text operation on a field the schema does not merge as `text`, or on a value that is not a string |
| `unsupported` | the operation is of a type this version does not define |
| `exists` | a `create` of an id that is taken; a new attach whose rows would take an id a record holds or overlap another attach of the writer; an attach of the name of an attach attached now; an element or character id that is taken |
| `missing` | the record or the attach is not there (an element or a character a field does not have skips its operation alone: [section 8.8](#88-shapes)) |
| `parentMissing` | the parent is not there |
| `parentKind` | the schema does not let the kind be placed under the parent (or at the root) |
| `cycle` | the parent is the record itself or under it |
| `notPlaceable` | a placed kind without a place, or a kind that is not placed with one, a null one included |
| `serverOnly` | a client writes a field the schema gives to servers (the rules tell a writer of a server by the top bit of its writer id) |

When more than one check fails, the reason is the first in the order of
[Appendix B](#appendix-b-the-order-of-the-checks), so every implementation gives the same.

The points an operation writes are checked against the axes of their shape
([schema.md, section 1.6](schema.md#16-axes)): the points of a `create`, a `set` and each `set`
of a `setMany` against the key of the value they write, the points of a `vertexMove`, a
`vertexInsert` and a `partInsert` against the key of the value the record holds when the
operation is applied. The check reads the operation and its record only: it reads no record the
record is under and no other record, so it gives the same answer wherever the record is placed
and whatever the others hold. A field without `axes` takes points of finite numbers only, of no
null. A point that does not fit is `invalid`, so a point written without the value of an axis its
shape has is refused and never kept without it. The check comes before whether the record is
live, so a point written to a record that is not live is checked as any other.

A write of something that is not live is not a failed check, and does not skip its batch: its
value is kept in the tombstone, and its status is `tombstoned`. The record stays deleted, and shows
the value when it comes back (a restore, or its attach attached again). Whether its writer
saw the delete or not makes no difference. So are kept:

- a write of a field of a record that is not live, and a write of a field of a row of a detached
  attach
- a write of an element that is a tombstone or is under one, and an element added in a part
  that is a tombstone or is under one
- a `create` under a parent that is not live: the record is made, under its parent, and is not
  live
- what an operation of many records gives a record of its selection that is not live

A move is not kept: a `place` of a record that is not live, or under a parent that is not live,
and an `attach` under a parent that is not live, are skipped alone with the status `notLive`,
and the rest of their batch is applied. The record stays where it was, and a record that comes
back comes back where it was when it went; the rows of an attach skipped so are not made. Whether
the writer saw the delete or not makes no difference here either. So a move never brings a record
back, and never puts one where it is not live.

A write never brings a deleted record back; only a `restore` does. Deleting a record, an element
or a character that is a tombstone already changes nothing (`unchanged`). Deleting one that is
not live only for a container (a record or a part above it that is a tombstone, the detached
attach of a row) makes it a tombstone of its own, with the status `tombstoned`: when its container
comes back, it stays deleted, so the delete of a writer who had not seen the container go keeps
its effect whatever the order in which the two come. When an operation before in the same batch
made one of its containers a tombstone, or detached the attach of one, the delete changes nothing
(`unchanged`), and it comes back with its container: the undo of a batch that deletes a container
and what is in it brings them back by bringing back the container.

### 8.6 Delete and restore

- `delete` makes the record a tombstone; its fields and place are kept
- `restore` with its condition makes it live again
- A container brings back everything under it, because a record under it was never deleted on
  its own. A record deleted on its own while the container was deleted (by a writer who had not
  seen the container go) stays deleted

### 8.7 Blocks

- An attach of a new name (one no attach of the document has) checks that the writer of its ids is
  the writer of the batch (any writer for a batch of a writer of a server, [section
  3.2](#32-record-ids)), that `first` is 1 or more, the range of its ids and its place, and that its
  parent is live (else it is skipped alone, `notLive`), then adds a record for every row the attach
  counts: the values of its fields are those of the row of the block, from `row` ([section
  7.2](#72-blocks)), its revisions are the attach, and it is a row of the attach. An attach of the
  same block under another name, of the same rows or of others, is another attach, with records of
  its own
- A detach makes the attach it names detached: every row of the attach is no longer live, with
  what any writer wrote in it, and so is every record under a row. The rows stay records with their
  values; a write of a field of a row of a detached attach is kept in it (`tombstoned`), a move of
  it is skipped (`notLive`), and a delete of it makes it a tombstone of its own (`tombstoned`),
  which stays when the attach is attached again. So taking an import back takes it away whole,
  with what other writers changed in it since
- An attach of the name of a detached attach (a redo) holds the same `block`, `kind`, `writer`,
  `first`, `count`, `row`, `parent` and `key` as the attach before it (else it is `invalid`; a `row`
  of 0 and an absent one are the same), under a parent that is live (else it is skipped alone,
  `notLive`), and makes the attach attached again: its rows are live again with their values as they
  are now, the writes of other writers included, where they were. A row that a writer deleted stays
  deleted. A redo makes no id, so any writer may write it, as any writer may write a detach
- An attach of the name of an attach that is attached is `exists`

### 8.8 Shapes

A shape is merged element by element, each element a target of its own
([section 8.3](#83-writes-of-one-target)):

- Moves of different vertices, inserts and deletes of different elements all stay
- Of two moves of the same vertex, the one the sequencer took later stays. While a writer drags
  a vertex, its replica shows the drag over what others wrote; once the drag is written, the
  move that comes later stays
- A move of a vertex that comes after its delete is kept in the tombstone (`tombstoned`), and the
  vertex stays deleted. A delete that comes after a move deletes the vertex where it was moved
- A delete of a part does not meet the writes of the elements in it (as a delete of a record
  does not meet its fields): the part is deleted, and a write of an element in it that comes
  after is kept in the tombstone (`tombstoned`); a delete of an element in it that comes after makes
  the element a tombstone of its own, which stays when the part comes back
  ([section 8.5](#85-checks))
- An element added after an element goes right after it, and one added before an element goes
  right before it, a tombstone included. Of two elements added right after the same element, the
  later serial goes right after it; of two right before the same element, the later serial goes
  right before it
- An insert at the root that names no element is applied only when the root holds none,
  tombstones included; else it is skipped alone (`missing`): its writer saw a shape without
  elements, which a whole write has filled since. It needs a shape: on a field that holds none, null
  included, it is `missing` too
- A restore of a vertex or a part holds when the delete it names is the revision of the
  tombstone; it does not look at the parts the element is in (as the restore of a record does
  not look at its containers)
- The axes of a shape change only with a whole write: a vertex or a part is written against the
  axes the shape holds when it is applied ([section 8.5](#85-checks))
- A whole write (`set`) of a shape field is applied as any later write, and makes new elements.
  It keeps none of the elements before it as tombstones: they are part of the value it replaced,
  not something deleted. A write of an element the field does not have (a whole write before it,
  or a replace, may have taken the element away) is skipped alone with the status `missing`,
  whenever it comes (written offline too), and the rest of its batch is applied. The elements an
  operation names are looked up before the list, the kind of the elements and the axes are
  checked ([Appendix B](#appendix-b-the-order-of-the-checks)), so such a write is `missing` and
  never goes into a value its writer had not seen
- A batch that writes a shape whole and then writes the elements of that write
  ([section 3.3](#33-element-ids)) needs its whole write: when another writer wrote the same value
  first, the whole write changes nothing (`unchanged`) and makes no element, and the writes of
  its elements are `missing`

### 8.9 Replace

`replace` puts back the state of the snapshot it names (its version): every batch after the
serial of the version and before the replace no longer takes effect, the records are as the
snapshot holds them, and every target is then last written by the replace.

- A record the snapshot does not hold (one made after the version) becomes a tombstone with its
  fields, as if it were deleted: it is not taken away, and a write of it that comes after the
  replace is kept in it (`tombstoned`, [section 8.5](#85-checks)); a move of it is skipped
  (`notLive`)
- An attach the snapshot does not hold (one made after the version) becomes detached, as if a
  detach took it back, and its revision is the replace: its state is not taken away, so its rows
  stay rows of it, as a snapshot reads them ([section 13.1](#131-snapshots)), and a later snapshot
  may share them, as rows the replace deleted ([shared rows](#shared-rows)). A write of one of its
  rows that comes after the replace, named by its id or as a row, is kept in it (`tombstoned`); an
  attach of its name again with the same members makes it attached, and its rows stay tombstones
  ([section 8.7](#87-blocks))
- A row the snapshot shares ([section 13.1](#shared-rows)) is a record the snapshot holds, as a row
  of one of its blocks is
- What the product does not restore, which the snapshot holds as it was ([section
  14](#14-versions)), keeps the value it had before the replace
- A batch written before the replace and applied after it is applied as any other batch, over
  the restored state ([section 14](#14-versions)): its writes stay. A write of an element or a
  character the version does not hold (one added after the version) is `missing`, as after a
  whole write ([section 8.8](#88-shapes)): the replace keeps no tombstone of them. The replace
  takes back the batches after its version as an undo takes back a step: they come back only by a
  later replace to a version that holds them
- A condition written before the replace does not hold, since the replace is the revision of
  every tombstone
- A text that a `set` of its field wrote whole, and not what made its record, keeps the table of
  its characters after the replace ([section 5.6](#56-texts)): its characters have the ids of that
  `set`, which the replace takes away as the revision of the field, so the table keeps their ids.
  An empty text (`""`) that a `set` wrote has no character, and keeps no table
- A field the schema merges as `max` keeps the larger of its value before and the value of the
  snapshot

### 8.10 Results

Applying a batch gives one result per operation, or the reason it was skipped whole with the
index of the operation (-1 when the writer, the batch number, the seen serial or the previous
writers of the batch are malformed).

| Status | Meaning |
| --- | --- |
| `applied` | applied |
| `unchanged` | it would change nothing |
| `tombstoned` | it wrote something that is not live: its value is kept in the tombstone |
| `conditionFailed` | its condition did not hold |
| `missing` | it names what is not there: an element the field does not have ([section 8.8](#88-shapes)) |
| `notLive` | it moves a record that is not live, or to a parent that is not live (a `place`, an `attach`): skipped alone ([section 8.5](#85-checks)) |
| a reason of [section 8.5](#85-checks), but `invalid` and `unsupported` | an operation with a condition skipped alone ([section 8.4](#84-conditions)) |

An operation of many records has one result for all the records of its selection, each written
as one operation of its own would be ([section 8.13](#813-many-records)): `applied` when it changed
a record that is live, else `tombstoned` when it changed only records that are not live, else
`unchanged`, when it changed no record or its selection names none. A `restoreMany` has one
result as a `textRestore` has: `applied` when it brought back a record, with the tombstones whose
condition did not hold in `lost` ([section 8.13](#813-many-records)).

The result of an operation is `{status}`, and that of a `textRestore` and of a `restoreMany`
`{status, lost}`: `lost` is the ids of the characters, or of the records, that are tombstones whose
condition did not hold, in the order of its `characters` or of its selection (empty when it held
for every one, or when the operation stopped before its condition). A row of a selection is there
by the id of its record. Every replica gives the
same results, so the writer of a batch learns what became of it by applying its own batch, without a
message of the sequencer. A write that a later write of the same target replaced is not a result:
the results do not tell a writer that another wrote over it.

### 8.11 The summary of a state

The summary of a state is one value holding all of it: the serial, every record in the order of the
UTF-8 bytes of its id (its kind, place, tombstone, whether it is live, its fields as readers see
them, the writes that made it and replaced it, its sparse revisions, the name of the attach it is a
row of, the elements of its shapes and the characters of its texts written character by character,
with their ids, tombstones and writes), every attach in the order of the UTF-8 bytes of its name
(its name, its block and the other fields of its `attach`, `row` only when it is not 0, and its
state: whether it is attached and its revision) and the order of the children of every parent, and
what an extension adds to it ([section 22](#22-extensions)). Revisions are
`[serial, writer, batchNumber]`. The order has one member for each parent a record is placed under,
the root as `$root`, and lists the records placed there, those that are not live too: it has no
member for a record with no child, nor for the root of a document that holds no record there.

The digest of a state is the SHA-256 of the canonical bytes of its summary, in hex. Two replicas
hold the same state when their digests are the same. The test vectors give the summary and the
digest after their batches. A snapshot does not carry the digest of its state: no reader holds its
summary whole. It carries the summary digests of [section 13.1](#131-snapshots), by which a
replica that holds the state at its serial finds two implementations of the rules that drifted
apart.

### 8.12 Texts

A text is merged character by character, each character a target of its own:

- `textInsert` makes new characters and meets nothing. With `after`, they go right after that
  character; with `before`, right before it; with neither, at the start. A character named that
  is a tombstone keeps its place, so they go next to it. Of two inserts right after the same
  character, the later serial goes right after it; of two right before the same character, the
  later serial goes right before it
- `textDelete` is applied character by character. A character that is a tombstone already is
  `unchanged`. A delete meets no other delete and no insert
- `textRestore` brings back each character that is a tombstone whose revision is the delete its
  condition names, and a character that is not a tombstone is `unchanged` for it, as for a
  `restoreMany` ([section 8.13](#813-many-records)). It is `applied` when it brings back one
  character at least, and names in `lost` the tombstones whose condition did not hold. When it
  brings back none, its status is `conditionFailed` when the condition did not hold for a
  character, else `unchanged`
- A `textInsert` into a field that holds no value starts from the empty string
- A whole write (`set`) of a text field is applied as any later write and makes new characters.
  It keeps none of the characters before it as tombstones. An operation that names a character
  the field does not have is skipped alone (`missing`), as for the elements of a shape
  ([section 8.8](#88-shapes))

The length of a text is a limit of the sequencer, not a rule.

### 8.13 Many records

`setMany` ([section 7.6](#76-many-records)) is, for each record of its selection, a write of its
field, and meets the other writes of the field as any write does: the later serial stays.

- Each record of its selection is checked as a `set` of it is, in the order of the selection
  ([Appendix B](#appendix-b-the-order-of-the-checks)). The first record that fails a check skips
  the batch whole with that reason, whatever the records after it
- A record named twice is checked and written once
- Each record is then written as a `set` of it is: a record that holds the value already is
  `unchanged` and keeps its revision, and one that is not live keeps the value in its tombstone
  ([section 8.5](#85-checks)). The operation has one result ([section 8.10](#810-results))

`deleteMany` is, for each record of its selection, a `delete` of it, and `restoreMany` a `restore`
of it with the condition of the operation ([section 8.6](#86-delete-and-restore)):

- Each record of the selection of a `deleteMany` is checked as a `delete` of it is, in the order of
  the selection; the first that fails a check skips the batch whole with that reason. A
  `restoreMany` is checked for its condition, then for each record in the order of the selection
  for whether the record is there: one that is not skips the operation alone (`missing`), as a
  check that fails skips any operation with a condition ([section 8.4](#84-conditions)), and brings
  back none
- A record named twice is checked, and deleted or brought back, once
- The records are then deleted, or brought back, one after another in the order of the
  selection, and those before a record are for it as operations before it in the same batch
  ([section 8.5](#85-checks)). So a record whose container the same `deleteMany` made a tombstone
  before it changes nothing (`unchanged`), and comes back with its container
- A `deleteMany` is `applied` when it made a live record a tombstone, else `tombstoned` when it
  made only records that were not live tombstones of their own, else `unchanged`
- A `restoreMany` brings back each record of its selection that is a tombstone whose revision is
  the delete its condition names, and a record that is not a tombstone is `unchanged` for it. It is
  `applied` when it brings back one record at least, and names in `lost` the records that are
  tombstones whose condition did not hold ([section 8.10](#810-results)). When it brings back none,
  its status is `conditionFailed` when the condition did not hold for a record, else `unchanged`

## 9. Applying ahead

A replica holds two states:

- The confirmed state: the batches applied in the order of their serials, or opened again from a
  snapshot by a `reset` ([section 12](#12-catching-up))
- The shown state: the confirmed state with the writer's own batches that wait for their
  serials applied over it, in their order

When the writer makes a batch, the replica applies it over the shown state at once, with the
serial the confirmed state has as the seen serial. A batch that would be skipped whole even now
is not sent.

When a batch of another writer comes with its serial, the replica applies it to the confirmed state
and makes again only the records it changed that the waiting batches also write: their shown copies
are dropped and the waiting batches are applied to them again under the rules. It also makes again a
record that one of the two moves (`place`) while the other changes whether the record or its new
parent is live (a delete or a restore of a container above it, a move of a container, a detach or an
attach, a replace): the move is applied only when both are live ([section 8.5](#85-checks)). The
same goes for a waiting delete or restore of a record whose container changes. Whatever a replica
makes again, the shown state is the one the waiting batches give when they are all applied in their
order over the confirmed state: each is judged by the containers as they are at its turn, and one
skipped whole there, such as a move that would now make a cycle, shows nothing and still waits for
its serial. A waiting write of a target another writer wrote first therefore still shows: the own
batch will have a later serial, and its write will stay. A waiting write of an element or a
character that a whole write of another writer took away does not show: it is `missing`
([section 8.8](#88-shapes)).

When an own batch comes back with its serial, the replica applies it to the confirmed state at
that serial and makes again the records it wrote. It takes then the previous values of its step
from the confirmed state ([section 10.1](#101-steps)). A batch skipped whole is kept for its
writer ([section 17](#17-offline)), and every record it wrote shows what the confirmed state and
the batches still waiting give.

The confirmed state takes only the batch of the serial after its own. A batch of an earlier
serial is dropped, and a gap is filled by asking `catchUp` again. A replica that sent `catchUp` and
waits for its answer does not ask again when it sees a gap meanwhile. An `accepted` that comes
before the confirmed state reaches its serial is kept: its batch leaves the waiting batches (it is
not made again under a new writer id, [section 11.5](#115-taking-a-batch)) and stays over the
shown state until the confirmed state reaches or passes its serial. When a `reset` takes the
confirmed state past it ([section 12](#12-catching-up)), it leaves the shown state, since the
snapshot holds it. A refusal has no serial and leaves the waiting batches when it comes.

## 10. Undo

An undo takes back the last step of its writer, and only what that step changed: each target the
step wrote goes back to its previous value, the value it had before the step
([section 10.3](#103-previous-values)). It takes back nothing another writer did. The writer
writes the undo as a batch of its own, with the operations of
[section 10.2](#102-the-operations-of-an-undo), and the rules apply it as any other batch.

- A target the step wrote and another writer wrote after it is written over by the undo, as by
  any later write ([section 8.3](#83-writes-of-one-target))
- A target the step did not write keeps what other writers did, and what the undo puts back
  carries it: a field another writer set stays set, a vertex another writer moved stays moved
- A step that wrote a shape or a text field whole wrote one target: every element or character
  of the field, those before it, those it made and those another writer added after it. Its undo
  puts back the whole value before it, so what other writers wrote to the elements of the value it
  wrote is not carried. A step that wrote one element or character does not count a later whole
  write of its field as a write of that target
- A redo takes the undo back the same way: its writer writes the targets of the step the undo
  took back that it can write ([section 10.1](#101-steps)), with the values they had just before
  that undo, as a later write. A field another writer set again after the undo is written over,
  and a target the step did not write keeps what other writers did

### 10.1 Steps

- A step is one batch. A drag writes once, when it ends; the batch of an import is one step
- A writer may join the batches of one edit into one step (a text written as it is typed, a
  record made and then named), all under one writer id: when the instance gets a new writer id,
  the step ends. The step is put back to what was there before its first batch,
  and a record the step made is deleted. A batch made off the history that only makes records
  (`create`, `max`) may be taken onto it while it waits, for an edit that joins it
- Which targets an operation changed is read from the shown state before its batch; that is all
  that is read from it. A step that writes one target twice is put back to the value before the
  step, once: a step that writes a field whole and writes the elements or characters of the same
  field, in one batch or in batches it joins, in either order, is put back by the whole value of
  the field before the step
- The previous values of an own step are taken when its `accepted` is applied to the confirmed
  state ([section 9](#9-applying-ahead)): the shown state before it may lack a batch of another
  writer that had its serial first. An undo of the step before its `accepted` (the step still
  waits, or the replica is offline) is written with values taken from the shown state
- An undo or a redo writes an operation only when it can take effect in the shown state, read
  operation by operation after the operations before it in the same batch (a container the batch
  brings back counts as live): a write of the values or the characters of a record, and a
  `delete`, when the record is live; an operation of a vertex or a part when the record is live
  and the element is neither a tombstone nor under one; a restore and an `attach` when the parent
  and the ancestors of what they bring back are live; a `detach` when the parent of the attach and
  its ancestors are live; a `place` when the record and its new parent are live. An operation of
  many records names only the records of its selection it can take effect on so. So an undo and a
  redo never move a record into a container their writer sees deleted
- A step holds, for each of its targets, whether it is in effect or taken back. An undo writes
  the targets in effect that it can write, and marks them taken back; a redo writes the targets
  taken back that it can write, and marks them in effect. A target it cannot write keeps its mark,
  and goes with the step: when the step is redone and undone again, it is taken back if it can be
  written then. A target that is already taken back, of a record that is not live, of an element
  that is a tombstone or under one, or of an element or a character the field does not have, in
  the shown state, cannot be written, nor can a restore whose condition does not hold in the shown
  state. A whole write of a field cannot be written only when it is taken back already or its
  record is not live, whatever elements the field has
- The marks of an own step are taken again when the `accepted` of the undo or the redo is applied
  to the confirmed state, as its previous values are: a target whose operation the rules skipped
  is as it was before, and one the rules kept in a tombstone (`tombstoned`) is as written
- An undo that can write no target writes nothing and sends nothing, and is still one undo of
  that step: it moves the step to the steps that may be redone, as an undo that writes does, so
  the next undo takes back the step before. A redo that can write no target moves the step back to
  the steps that may be undone the same way
- The history has no limit of steps
- A batch not sent yet that is the last waiting batch is dropped instead of being taken back,
  unless its step joins other batches
- A batch skipped whole leaves the history of its writer. After a `replace`, the history is
  emptied: nothing before it can be taken back. So is it when the instance makes a new writer id
  after `collision`, or on opening as a copy of another instance ([section 3.1](#31-writer-ids))
- A writer that is read-only does not undo. The rules read no locks: an undo is applied whatever
  a product locked, and the product decides whether a writer may start one while it is locked

### 10.2 The operations of an undo

- `set` is put back by a `set` of the previous value of the field, and `vertexMove` by a
  `vertexMove` of the vertex to its previous position. `setMany` is put back by a `set` of the
  previous value of the field of each record of its selection that the step changed: a record
  that held the value it wrote (`unchanged` for it, [section 8.13](#813-many-records)) is not put
  back, as a `set` that changed nothing is not. A whole write of a shape or a text field and the
  operations of its elements or characters in the same step are put back together by one `set` of
  the previous value of the field
- `create` is put back by `delete`: the record goes, with what other writers wrote in it since,
  and a redo brings it back with that
- `delete` is put back by `restore`, with the condition that names the delete; `restore` by
  `delete`. `deleteMany` is put back by a `restoreMany` of the records of its selection the step
  made tombstones, with the condition that names the batch of the `deleteMany`, and
  `restoreMany` by a `deleteMany` of the records it brought back: a record it left `unchanged` is
  not named, as for a `setMany`
- `place` is put back between the records that were next to it before, where they are now after
  the operations before it in the undo: after the one that preceded it when it is still under that
  parent, else before the one that followed it, else at the end. A record another writer added
  there stays where it is
- `attach` is put back by `detach`, and `detach` by `attach`: an import goes, with what other
  writers changed in its rows, and a redo brings it back with that
- `vertexInsert` and `partInsert` are put back by deletes; `vertexDelete` and `partDelete`
  by `vertexRestore` and `partRestore`: the element comes back from its tombstone with its id
  and its place
- `textInsert` is put back by a `textDelete` of the characters it made, and `textDelete` by a
  `textRestore`
- `max`, `replace` and `migrate` are not put back

A batch that undoes a step holds the operations that put back the step, in the reverse order of
the operations of the step. A point is put back to
its previous absolute position, never by subtraction, so a move and its undo add no rounding.

### 10.3 Previous values

- The history of a writer keeps, for each step, what the step did and the previous values of
  what it changed. The previous values are held in memory, within a budget of memory the product
  gives the history; they are not written to the storage of the device
- Over the budget, the history releases the previous values of the oldest steps first and keeps
  the steps. A step whose previous values the history does not hold is not taken back, and the
  replica tells its writer
- The previous values of a step stay after its undo, for its redo. The history releases them
  when the step leaves it: a new edit empties the steps that may be redone, a replace or the end
  of the document empties the history
- A step that makes, deletes or attaches is put back and redone with `delete`, `restore`,
  `deleteMany`, `restoreMany`, `attach` and `detach`, and needs no previous values
- An extension may take a step back by naming it rather than by writing its values, and get the
  previous values of a step from a server ([section 22](#22-extensions))

## 11. Connection

### 11.1 Transport

The protocol is a stream of messages in both directions between a replica and a sequencer. Over
a WebSocket, each binary frame holds one message: the canonical bytes of an object value in the
compact form ([section 11.8](#118-the-compact-form)) whose member `type` names the message. A
message of an unknown type is ignored. A message that cannot be decoded closes the connection. A
text frame holds no message, whatever its bytes: the side that receives one ignores it or closes the
connection.

The messages on a connection keep their order. A sequencer sends the batches with their serials
in the order of the serials, and sends `accepted` of a batch in the place of its serial.

### 11.2 Hello

The replica sends first:

| Member | Value |
| --- | --- |
| `type` | `hello` |
| `protocol` | `tsuzuri/1.0` |
| `document` | the document id |
| `writer` | its writer id |
| `adopt` | optional: writer ids whose waiting batches it sends for an instance that closed |
| `seen` | the serial of its confirmed state (0 when it has none) |
| `schema` | `{name, version}` of its schema, the version `MAJOR.MINOR` |
| `capabilities` | the capabilities it uses ([section 19](#19-requirements-and-capabilities)): `presence` when it shows presence, its own or that of the others |
| `credential` | the credential, opaque to the protocol |

The credential is taken again before every connection; it may be short-lived. A client that
cannot add headers to its WebSocket may put the credential in the subprotocol; the operator of
the sequencer decides. The protocol never reads it.

Anyone may send a `hello`, before the sequencer knows who it is. So the sequencer may close the
connection with `invalid` for a `hello` of more than 16 KiB, without reading the rest of it. A
replica should keep its `hello` within that size: its credential leaves room, and it names in `adopt`
the writers that fit, about 1,000 of them, and the others on a later connection.

### 11.3 Welcome

| Member | Value |
| --- | --- |
| `type` | `welcome` |
| `protocol` | the version it speaks |
| `serial` | the serial of the document now |
| `snapshot` | the latest snapshot as `{name, serial, summaryDigest}` (the name of its manifest, its serial and its summary digest, [section 13.1](#131-snapshots)), or null when there is none |
| `capabilities` | the capabilities it has |
| `limits` | its limits ([section 11.7](#117-limits)): `{batchBytes, recordBytes, records, presenceBytes}`, 0 for none |
| `durable` | whether `accepted` means the batch survives a crash of the sequencer |
| `readOnly` | whether the connection may write |

A replica whose schema has another name or another major version than the schema of the document (as
the sequencer keeps it: [section 7.4](#74-the-document)) is closed with `schema` and must not apply
batches. Replicas of one major version and different minor versions work together: the rules leave
open what a minor version added ([schema.md, section 1.4](schema.md#14-versions)), so they decide
every batch the same way, and a replica keeps and passes on the kinds and fields it does not know.

A replica should send nothing but its `hello` before it receives `welcome`: it knows neither the
limits nor the capabilities yet. A sequencer that receives a batch before refuses it not for good
(`busy`, and `outOfOrder` for the later ones of its writer) or keeps it until after `welcome`, and
may drop any other message. Before `welcome` a sequencer sends only `closing` and the refusals of
such batches. There is one exception: a batch of a connection that may not write and that names more
writers than the sequencer keeps, it may leave unanswered and close the connection ([section
11.8](#118-the-compact-form)).

When `durable` is false, a product must not show its writer that a batch was saved, only that it
was sent.

### 11.4 Messages

| From | `type` | Members |
| --- | --- | --- |
| replica | `batch` | the members of a batch ([section 6.1](#61-a-batch-as-its-writer-sends-it)) |
| sequencer | `accepted` | `writer`, `batchNumber`, `serial`: the batch was given its serial |
| sequencer | `refused` | `writer` (as text), `batchNumber`, `retryable`, `reason`, for a limit `limit`, `limitValue`, `current`, and for `rules` `skipped` (`{reason, operation}`, as in a result) |
| sequencer | `batches` | `batches`: batches with their serials and what the sequencer added, in order; `user` is `{id, verified}` |
| replica | `catchUp` | `serial`: asks for the batches after it |
| sequencer | `reset` | `snapshot`: the batches asked for are no longer kept; open from the snapshot (null: from the empty document) |
| both | `presence` | [section 16](#16-presence) |
| sequencer | `notice` | `body`: a message of the operator, passed to the product as it is |
| sequencer | `permission` | `readOnly`: the permission of the connection changed |
| sequencer | `maintenance` | `on` (true or false): while it is on, the sequencer takes no batches of the replicas |
| sequencer | `closing` | `reason`, `retryable`, and `retryAfter` when told: the connection ends; when not retryable, the replica does not connect again |
| replica | `snapshotPut` | `serial`, `name`, `summaryDigest` (as in `welcome`): a snapshot the replica made and stored |
| sequencer | `snapshotReady` | `name`, `serial`, `summaryDigest` (as in `welcome`): a new snapshot of the document |

A replica applies its own batch when its `accepted` comes, at its serial, from the copy it kept
(when the confirmed state reaches that serial, [section 9](#9-applying-ahead)). Other replicas
receive it in `batches`. The `batches` that answer `catchUp` hold the batches of every writer, its
own and those of its previous writers and of a writer it adopts included: such a batch is
applied once, as its `accepted`.

A sequencer tells its replicas of a snapshot a job of a server made (`snapshotReady`). A replica
that holds the state at its serial may compare the snapshot with its state: the blocks of the
snapshot it holds, by their summary digests ([section 13.1](#131-snapshots)), and the shared rows
whose blocks it holds, one by one, since no digest is of them: whether the summary of its record is
that of the record the snapshot gives the row ([shared rows](#shared-rows)). It reports a block or a
shared row that differs. That is all this protocol asks. When one differs, a replica of a sequencer
with the capability `serverOnlySnapshots` takes the snapshot of the sequencer as right: it opens
from it as after a `reset`, with its waiting batches as they are, at most once in a session, and
after that only reports. When none differs, it keeps its state.

A sequencer that tells its replicas of a maintenance (`maintenance` with `on` true) tells it also to
each replica it welcomes meanwhile, after `welcome` and before any batch, and tells its end to every
connection it told. A replica takes a new connection to be out of maintenance until it is told. A
sequencer may refuse a batch with `maintenance` ([section 11.6](#116-refusals)) without this message.
During a maintenance it still takes the batches of the job the maintenance is for, which the replicas
receive as any other.

A retryable `closing` may hold `retryAfter`, a number of milliseconds: the replica does not
connect again before that time. A sequencer that turns away many connections at once tells each
a time of its own, so that they do not come back together. Without `retryAfter`, the replica waits as
after any other end of a connection.

A `closing` names its reason by one of these. A replica that does not know a reason goes by
`retryable`.

| Reason | Retryable | When |
| --- | --- | --- |
| `invalid` | no | the `hello` cannot be read, or is of more than 16 KiB |
| `credential` | no | the credential is refused |
| `permission` | no | the permission to read the document was taken away |
| `protocol` | no | the sequencer does not speak the major version of the protocol |
| `schema` | no | the schema of the replica is not of the name and the major version of the document, which a `migrate` may have moved ([section 7.4](#74-the-document)) |
| `full` | yes | the sequencer takes no more connections now; it tells `retryAfter` |
| `unavailable` | yes | the sequencer cannot serve the document now |
| `shutdown` | yes | the sequencer stops |
| `behind` | yes | the connection fell too far behind what it is sent, or may not write and named more writers than the sequencer keeps of such a connection ([section 11.8](#118-the-compact-form)) |
| `moved` | yes | the sequencer no longer holds what the connection was told |
| `writerInUse` | yes | another connection named a writer of the connection and took it over, the `writer` of the connection belongs to another user, or the connection named a writer that a connection of another user, or of no verified user, names ([section 11.5](#115-taking-a-batch)) |

### 11.5 Taking a batch

The sequencer, for each batch, takes these steps, and the first that answers the batch ends them.
Step 1 comes before step 2, and step 2 before steps 3 and 4; the checks of steps 3 and 4 come in any
order, since what a batch holds against some limits is known only once it is applied. In step 1
`outOfOrder` comes before the comparison with the log. So a batch the log holds, sent again with the
same digest, is answered `accepted` even when its connection may no longer write (step 1 says of
which writers) or another connection holds its writer: where this document says that the batches of
a connection or of a writer are refused, it speaks of those step 1 does not answer. Two answers may
come at any step: a refusal not for good because the sequencer cannot take the batch now (`busy`,
`maintenance`), and `invalid` for a batch that breaks its form ([section
6.1](#61-a-batch-as-its-writer-sends-it)) or has no readable form ([section
11.8](#118-the-compact-form)).

1. Takes the batches of each writer only in the order of their numbers, growing; a number the
   writer left unused ([section 3.4](#34-batch-numbers-and-document-ids)) is no gap. It keeps the
   highest number it took of each writer ([section 15](#15-the-log)). Once it refuses a batch not
   for good, it refuses not for good (`outOfOrder`) the later batches of the same writer on that
   connection, and the replica sends them again in order from the one refused. A batch whose
   number is not above the highest is one it may have: when the log holds a batch of that writer
   and number, found by an index of the writers and numbers of the log, the sequencer compares
   their digests. With the same digest it answers the `accepted` it had. When the log no longer holds
   that number, it cannot tell, and refuses the batch for good (`unverifiable`): its replica keeps
   it for its writer ([section 17](#17-offline)), never applied twice and never dropped
   unknown. The digest of a batch is known only once its operations are read, which takes many
   times the memory of their bytes. So the sequencer may answer a batch of a connection that may
   not write without reading them, unless the writer belongs to the verified user of the
   connection (step 2): it then refuses for good a batch whose number is not above the highest
   (`unverifiable`), though the log holds it, and any other (`readOnly`). A batch of such a
   connection that names more writers than the sequencer keeps ([section
   11.8](#118-the-compact-form)) is `readOnly` before any of this. A batch the log holds with
   another digest is refused for good as `collision` (two instances that share a writer id,
   which the check of a copied instance, [section 3.1](#31-writer-ids), leaves to a fault): the
   replica makes a new writer id and sends its waiting batches again under it, with new record
   ids for what they make, with no previous writers and an empty history. The writer id before
   is also the writer of the other instance, so the ids and names the batches made again take
   are never those the other instance made under it; a record or an attach of the other
   instance that the instance saw and named stays named
2. Refuses a batch of a read-only connection, of a writer of a server sent by a client, or of a
   writer the connection did not name or adopt. Refuses a batch of a writer the connection named
   while another connection held it (`writerInUse`): the connection may show presence as that
   writer, never write as it. Refuses a batch of a writer of another user the connection named in
   `adopt` (`writerInUse`), whatever its `previousWriters` name. Refuses a batch whose
   `previousWriters` names a writer that is not a writer of the user of the connection: the writer
   of a document belongs to the verified user who wrote its first batch, and a writer that never
   wrote a batch, or whose first batch came from a user not verified, belongs to none. A writer of a
   server belongs to none. So a batch never names the writer of another person as a writer of its
   instance
3. Checks its limits, and, with the capability `blocks`, that the document holds every block the
   batch attaches (`blockMissing`; an attach whose `block` is not a name is `invalid`), and that
   each such block is of an import, holds `row + count` rows or more (`row` is 0 when it is absent),
   and holds only columns of `kind` (`invalid` otherwise). The store keeps one of three states of
   each block: not read yet; read, at the first `attach` that names it, with the number of its rows,
   its columns (the name and the type of each, [schema.md, section 1.5](schema.md#15-blocks)) and
   whether it is of an import (no page holds what made its rows, deleted rows or revisions of
   cells); or not readable (a content that is not a block of Tabane), kept as a block of no row and
   no column, which every attach of it fails. A failure to fetch or read the file of a block, whose
   content does not change, is not kept: the sequencer refuses the batch not for good (`busy`) and
   reads the block again later. The columns are checked against `columns` of `kind` in the schema
   the sequencer holds for the document: of its major version ([section 7.4](#74-the-document)), at
   the highest minor version the sequencer knows. A column of the block is of `kind` when it is a
   column of `columns` of the kind, of the same type, or the `others` column of its `shape` column,
   a `value` column. A block holds a column only when one of its rows has a value in it, so it may
   lack a column of the kind. A sequencer that holds no schema of the document, or whose schema does
   not hold `kind` (a kind a later minor version adds), skips the check of the columns only, and
   checks the rest. The sequencer checks no id, parent or key of a block. A block of a snapshot is
   not of an import, so an attach of one is refused
4. May check the small records with the rules ([section 19.1](#191-the-check-of-the-small-records)),
   and refuse early a batch they skip whole for certain (`rules`, with the
   reason)
5. Gives the next serial, keeps the batch and what it added, then sends `accepted` to its writer
   and the batch to every other replica. Nothing is sent before the batch is kept

A batch refused with `writerInUse` may be of a replica that connected again before the sequencer knew
that its connection before ended. That connection is closed as the new one is taken in (below), so
the replica may first connect again, once, under the same writer id: it then most often holds it,
and sends its waiting batches again in order, as they are, from the one refused. When a batch is
refused with `writerInUse` on that connection too, the replica makes a new writer id. Once that
connection ended for another reason, the replica may do so again.

A replica need not wait for `collision` to know that another instance shares its writer id. The
batches it is sent may hold one of its writer id with a number it gave no batch yet, with the number
of a batch it dropped before sending, or with the number of a waiting batch and another digest: that
batch is of another instance. The replica may then make a new writer id as after `collision`, before
it sends a batch under the one it has: the sequencer would refuse the batch of a number both used,
and take the later batches, which their writer made over the one refused.

When its replica makes a new writer id (after `collision` or `writerInUse`), it first catches up
from the serial it has (`catchUp`, [section 12](#12-catching-up)). A waiting batch whose writer and
number a batch of the log holds with the same digest is its own: it takes it as its `accepted` and
it leaves the waiting batches. A batch of the log with the same writer and number and another digest
is not its own. Then it makes the other waiting batches again under the new writer id, in their
order: each with the next number of the new writer, the seen serial it had, and, after
`writerInUse`, the writer ids the instance had before in `previousWriters`. They are applied in the
order of their new serials, as any batch. A waiting batch that is skipped whole when applied over
the confirmed state, the waiting batches whose `accepted` came, and the batches made again before
it, as they are made again, with the ids and names it would take as made again, is not made again:
it is kept for its writer ([section 17](#17-offline)). The ids and names it would take are still
taken, and what later batches name of it takes them, so that a later batch never names a record or
an attach of the other instance under the writer id before; its batch number stays unused ([section
3.4](#34-batch-numbers-and-document-ids)). The records the batches made again make take ids of the
new writer, and the elements and characters they make and the conditions that name them follow the
new numbers. No block is written again: a block of an import holds no id a reader uses ([section
7.2](#72-blocks)). In the order of the waiting batches the sequencer did not take, those skipped
whole included, the first `attach` of each name whose `writer` is the writer id before and that no
batch of the instance whose `accepted` came holds is a new attach: its `writer` and `first` take the
next numbers of the new writer, as the ids of the records the batches make do. A later `attach` of
the same name (a redo that waits) takes the `writer` and `first` of that new attach. The names of
attaches the operations name (`attach` of a `detach`, the names of the `rows` of every selection an
operation holds, those of extensions included, and the name of a redo that waits) take the new names
by the same map as the ids of the records, and so do the `ids` of those selections; a redo of an
attach that a batch of the instance whose `accepted` came holds, and a redo of an attach of another
writer, keep their name, `writer` and `first`. After `collision`, a waiting redo of an attach the
other instance made under the writer id before cannot be told from a new attach of the instance: it
is made again as a new attach, a copy of the rows of its block. The elements and characters of the
rows of a new attach, which have the ids of the writer of the attach and the batch 0 ([section
3.3](#33-element-ids)), take the new writer in the operations that name them. A reference in a value
an operation writes (a field of `create`, the value of `set`, at any depth) to a record made again
takes its new id; a reference to any other record stays as it is. After `writerInUse`, every later
batch of the instance, not only those made again, holds the writer ids the instance had before in
`previousWriters`, so that the batches of the instance stay those of one instance.

A writer id is written by one connection at a time, the connection that holds it. A replica that
took over the waiting batches of a closed instance (holding the lock of their local store) names the
writer of that instance in `adopt`. A replica that connects again after its connection failed names
its writer id again, while the sequencer may not know yet that the connection before ended. The
sequencer decides of each writer id a `hello` names, in `writer` and in `adopt`, before it takes the
connection in:

- The user of a connection is the user of its credential when it is verified and its id is not
  empty; a connection of no such user is of no verified user
- A writer id that belongs to another user than that of the connection (step 2) is not the
  connection's to name, though no connection names it. When it is the `writer` of the `hello`, the
  new connection is closed with `writerInUse` before it is taken in, and its replica makes a new
  writer id. When it is in `adopt`, it is set aside: the connection does not hold it, closes no
  other for it and counts as no connection that names it, and its batches of that writer are
  refused (`writerInUse`, step 2). The connection is not closed for it, since its replica would name
  it again. What follows is of the other writer ids
- When another connection names the writer id (holds it, or named it while one held it), and that
  connection, every other that names it and the new one are of one verified user, the new
  connection is taken in. When a connection holds the writer id, the new connection does not hold
  it: its batches of that writer are refused (`writerInUse`, step 2), and its replica, when it
  writes, connects again under the same writer id or makes a new one. When none holds it, the new
  connection holds it
- When one of them is of another user, or of no verified user, the new connection is closed with
  `writerInUse` before it is taken in, and its replica makes a new writer id. One writer id it is
  refused for closes it, whatever the others are, but for one set aside

Once the new connection is taken in, the sequencer closes the connection that held the writer id
with `writerInUse`, after the batches it took of it. It takes away the presence of that writer and
tells the others so ([section 16](#16-presence)), unless another connection that names that writer
as its own shows presence: then it tells that presence `whole`, with the serial of the last batch it
kept of that writer or a later one. So a replica that connects again takes the place of its
connection before at once, and no one can take over the writer id of another person: one whose first
batch came from a verified user belongs to that user, whether a connection names it or not, and any
other is kept from others while a connection names it.

### 11.6 Refusals

A refusal is about one batch; the connection stays. `retryable` says whether the replica may send
the batch again: a refusal that is not retryable is for good.

| Reason | Retryable | When |
| --- | --- | --- |
| `readOnly` | no | the connection may not write |
| `collision` | no | the writer and number came with another digest |
| `unverifiable` | no | the number is not above the highest of the writer, and the log no longer holds the batch of that number to compare, or the connection may not write and the writer is not of its verified user |
| `writerInUse` | no | another connection holds the writer, the connection named it while another connection held it, or the connection adopted it and it belongs to another user ([section 11.5](#115-taking-a-batch)) |
| `invalid` | no | the batch cannot be decoded, cannot be written again in the compact form for the other replicas, or breaks [section 6.1](#61-a-batch-as-its-writer-sends-it); it names a previous writer of another user, or attaches a block that is not of an import, holds fewer rows than the `row + count` of the attach, or holds a column its kind does not have ([section 11.5](#115-taking-a-batch)) |
| `rules` | no | the sequencer checks the small records and the batch would be skipped whole for certain |
| `limit` | yes or no | a limit; the fields say which, its value and the value now |
| `blockMissing` | yes | the batch attaches a block the store of blocks does not hold for the document; the replica puts the block and sends the batch again |
| `maintenance` | yes | the sequencer takes no batches now |
| `busy` | yes | the sequencer cannot take it now |
| `outOfOrder` | yes | an earlier batch of the writer on the connection was refused not for good; the replica sends again from that one |

After `collision` and `writerInUse` the replica makes its waiting batches again under a new writer
id, but for the one time it may connect again under the same one after `writerInUse` ([section
11.5](#115-taking-a-batch)). What follows is of the other reasons.

A batch refused for good leaves the waiting batches; its replica keeps it for its writer
([section 17](#17-offline)) and takes it out of the history. It has no serial, so the other
replicas do not know it, and what the writer wrote over it cannot be carried from it
([section 6.1](#61-a-batch-as-its-writer-sends-it)). The later waiting batches stay as they are,
sent already or not: no operation is taken out of them, for the id of an element or a character
names its batch and a number in it ([section 3.3](#33-element-ids)). They are sent, and the rules
apply them as any other: an operation on a record the refused batch made is `missing` (and one that
puts a record under it `parentMissing`), which skips its batch whole, and that batch is kept for its
writer ([section 17](#17-offline)); a write of a record that was there before is applied over what
the other replicas hold.

### 11.7 Limits

The sequencer sends its limits in `welcome`: at least the most bytes of a batch, the most bytes
of a record, and the most records of a document. Limits are the operator's; the rules do not
read them. A sequencer that holds the small records only checks the bytes of what each operation
writes, and counts the records it holds.

`presenceBytes` is the most bytes of the presence of one writer: the canonical bytes of the value
`{state, drags}` that holds every member the writer shows at once. A sequencer without the
capability `presence` sends 0. A presence that would take its writer over the limit is not taken:
the sequencer takes away the members it names, as if their values were null, and passes that on.
While presences of the writer wait ([section 16](#16-presence)), the sequencer counts the members
that wait with the members it shows: a member that is shown and waits with another value is counted
once, with the larger of the two. So what a writer shows stays within the limit in whatever order
the presences that wait are passed on.

### 11.8 The compact form

The readable form names every member by its name and writes ids as text
([section 3](#3-identifiers)): it is the form of the API, the tools and JSON, and of the digest of
a batch. On a connection and in the log, messages and operations are in the compact form: their
members are named by numbers, and ids are numbers.

#### Members as numbers

Every member the protocol names has a number, written in place of its name as its decimal digits
without a leading zero, 9 at most (a member of more digits is a name). The members of a message, of
a batch, of an operation, of a condition and of the structures below are named so. The members of
the values a product gives are never renamed: the fields of a record (`fields`), a value (`value`),
the members of a presence and their values (`state` and `drags`), a credential (`credential`) and
the body of a notice (`body`).

| Number | Name | Number | Name | Number | Name | Number | Name |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | `type` | 16 | `kind` | 32 | `token` | 48 | `durable` |
| 1 | `id` | 17 | `fields` | 33 | `decision` | 49 | `readOnly` |
| 2 | `field` | 18 | `revision` | 34 | `batches` | 50 | `retryable` |
| 3 | `value` | 19 | (not used) | 35 | `protocol` | 51 | `reason` |
| 4 | `element` | 20 | `block` | 36 | `document` | 52 | `limit` |
| 5 | `at` | 21 | `first` | 37 | `adopt` | 53 | `current` |
| 6 | `parent` | 22 | `count` | 38 | `schema` | 54 | `skipped` |
| 7 | `key` | 23 | `in` | 39 | `name` | 55 | `operation` |
| 8 | `place` | 24 | `after` | 40 | `version` | 56 | `state` |
| 9 | `condition` | 25 | (not used) | 41 | `capabilities` | 57 | `drags` |
| 10 | `writer` | 26 | `snapshot` | 42 | `credential` | 58 | (not used) |
| 11 | `batchNumber` | 27 | `time` | 43 | `summaryDigest` | 59 | `body` |
| 12 | `seen` | 28 | `writers` | 44 | `limits` | 60 | `on` |
| 13 | `purpose` | 29 | `user` | 45 | `batchBytes` | 61 | `previousWriters` |
| 14 | `operations` | 30 | `verified` | 46 | `recordBytes` | 62 | (an extension) |
| 15 | `serial` | 31 | `route` | 47 | `records` | 63 | (not used) |
| 64 | `text` | 65 | `before` | 66 | `selection` | 67 | `rows` |
| 68 | `ids` | 69 to 78 | (extensions) | 79 | `character` | 80 | `characters` |
| 81 | `acceptedAt` | 82 | `retryAfter` | 83 | `limitValue` | | |
| 84 | `presenceBytes` | 85 | `whole` | 86 | `follows` | 87 | `attach` |
| 88 | `row` | | | | | | |

The numbers 62 and 69 to 78 are given by extensions ([section 22](#22-extensions)): an extension
gives the numbers of the members it adds, and two extensions do not give one number. 25 and 63
are not used and are not given again.

The members whose values hold members named so are `operations` (operations), `place`, `condition`,
`revision` and `selection` (`{rows, ids}`, of an operation), `batches` (batches with their serials),
`user` (`{id, verified}` in a batch, `{id, name}` or `{id}` in a presence), `snapshot`
(`{name, serial, summaryDigest}`), `schema`, `limits`, `skipped` and `follows`
(`{writer, batchNumber}`); a member of another name holds a value of its own. A member of a number
a reader does not know (of an extension it does not have, or of a later version) is kept under its
number; a member the protocol does not name keeps its name.

A batch a replica sends is the exception. One that holds such a number among its own members, those
of its operations or those of the structures in them has no readable form, so the sequencer cannot
take its digest ([section 6.1](#61-a-batch-as-its-writer-sends-it)): it refuses the batch
(`invalid`), and never keeps it without that member.

#### Ids as numbers

- Each side numbers the writers it names, from 0, in the order it first names them. A message
  that names a writer for the first time carries `writers`: the writer ids it adds to the table of
  its sender, in order, read before the rest of the message. The table of a side lasts as long as
  the connection. The sequencer sends its table so far in `welcome`. It may bound the writers that
  a connection that may not write adds to its table: it refuses the batch that adds one too many
  (`readOnly`), or leaves it unanswered before the `welcome`, and closes the connection with
  `behind`. The replica connects again with a new table
- A writer is its number. A record id of the current form is `[w, n]`: the number of its writer
  and its number. An element id is `[w, b, i]`: the number of its writer, its batch and its index
- An opaque id, null, and a value that is not an id of its member stay as they are

Only the members that hold ids are written so: `writer` of a batch (in `batch` and in `batches`) and
of `accepted`, and in the operations of [section 7](#7-operations): `id`, `parent`, `place.parent`
of `create`, `writer` of `attach`, `attach` of `detach`, `writer` of a condition `revision`,
`element`, `in`, `after`, `before`, `character` and `characters` of a text operation, and `ids` of a
selection and the names of the attaches of its `rows`, and the members of the operations of an
extension that it says hold ids. The values of fields are written as they are: a reference keeps its
id as text. Other messages (`hello`, `refused`, `presence`) write writers and ids as text.

#### Selections as bytes

In the compact form, the lists of a selection ([section 7.6](#76-many-records)) are written as
bytes (a value of bytes of Tabane) when that is fewer bytes. The bytes are numbers of variable
length: each is the unsigned LEB128 of its value (7 bits a byte, the lowest first, the high bit
set on every byte but the last), in its shortest form. A signed number d is made unsigned by
zigzag: 2d when d is 0 or more, -2d - 1 otherwise.

- The list of each `[attach, list]` of `rows`: each row or run in order, with d its start less
  the end of the one before (0 before the first; a row ends at its number + 1, a run
  `[first, count]` at `first + count`). A row is `zigzag(d) * 2`, and a run `zigzag(d) * 2 + 1`
  followed by its count
- `ids`, when each is a record id `[w, n]`: each id in order, as `zigzag(w - w')` followed by
  `zigzag(n - n')`, where `w'` and `n'` are those of the id before (0 and 0 before the first).
  When one is not (an opaque id, or a value that is not an id), `ids` stays a list

A writer writes a list as bytes only when the canonical bytes of the bytes are fewer than those of
the list, and the list otherwise (when they are as many too). A reader reads both. Bytes read back
to the list they were written from: its order, and each row or run as it was (a run of one row stays
a run). The rows of the attach `[0, 1]` (the record id of number 1 of the first writer of the table,
index 0), `[[0, 1], [0, [2, 3], 10, [4, 2]]]`, are `[[0, 1], 00 05 03 14 1b 02]` (the bytes in hex):
0 is a row (d = 0), `[2, 3]` a run (d = 2 - 1) of 3, 10 a row (d = 10 - 5), and `[4, 2]` a run (d =
4 - 11) of 2.

#### One encoding

Each form has one encoding, which every writer writes; a reader reads the lists of a selection
both as bytes and as lists. In the compact form, a member named by a name that has a number, a
string that is an id of its member, and a number of a writer not in the table are refused. So
are bytes of a selection that end inside a number, a run or an id; a number of more than 10
bytes, or not in its shortest form; a count of 0; a row or a number of an id before 0; and a row,
the end of a run or a number of an id over 2^53 - 1. In the readable form, a member named by a
number, an array in a member of an id, and bytes in place of a list of a selection are refused.

The vectors of `vectors/compact.json` give messages in both forms, and forms every reader
refuses.

## 12. Catching up

A replica that connects sends the serial it has (`seen` in `hello`, or `catchUp`). The sequencer
sends the batches after it, in order, then the batches as they come. When it no longer keeps
them, it answers `reset` with the latest snapshot and sends the batches after it: the replica
opens it, applies the batches after it, then applies again over it the batches it still waits
for. A waiting batch the snapshot holds already is answered `accepted` at a serial the replica
passed when it sends it again; it leaves the waiting batches without being applied again. An own
batch whose `accepted` came and that the snapshot passed leaves the shown state
([section 9](#9-applying-ahead)). A
replica whose serial is above the serial of the document (a sequencer that lost what it had not
kept durably) is reset the same way.

A replica that opens a document from the snapshot its `welcome` names may say so: it names the
capability `openFromSnapshot` in `hello`. To such a replica whose `seen` is 0, a sequencer whose
`welcome` names a snapshot may send only the batches after the serial of that snapshot, and a
sequencer that does so names `openFromSnapshot` in that `welcome`. The replica builds its document
from that snapshot only, never from the batches up to its serial: until it has read the
snapshot, it keeps trying, on the same connection or on a new one. It names the capability only
if it does so after every `welcome` that names a snapshot while its `seen` is 0. Its waiting
batches go as after a `reset`: a waiting batch the snapshot holds already is answered `accepted`
at a serial the replica passed when it sends it again.

## 13. Snapshots and blocks

### 13.1 Snapshots

A snapshot is the state of a document at a serial. It is a manifest of the Tabane format ([Appendix
A](#appendix-a-blocks-in-the-tabane-format)), stored as a block whose content is the manifest: its
file is a file of Tabane, whose parts may be compressed, and its name the SHA-256 of the manifest,
as for any block ([section 13.2](#132-blocks)). In a snapshot:

- the manifest lists the names of its blocks, with the range of their ids of each writer, the
  parents of their rows, the keys of their first and last rows and the extents of their points
  ([Tabane, section 7][tabane-7-a-manifest]), for a replica that fetches what it shows first. The
  column the manifest names for its extents is the `others` column of the shape of the kind of the
  rows of a block, and its key the key of `axes` of the shape field ([schema.md, section
  1.6](schema.md#16-axes)): a block has an extent per value of the key, so that no extent puts
  together points whose z or m are measured from two things, and the rows of a value without the key
  are in its one extent. A block of a kind whose shape field has no `axes` names no column, and
  every row is in its one extent
- each block says what made its rows and the revisions of the targets written after, as the
  revisions of its cells
- the `extra` of the manifest holds `serial`, the serial of the snapshot; `inlineRecords`, the
  summaries of every record of a kind the schema does not mark `bulk`; `inlineBulkRecords`, those of
  the records of a bulk kind that are not rows, each list in the order of the UTF-8 bytes of the ids;
  `blockStates`, the state of every attach, as in the summary of a state; `sharedRows`, the rows the
  snapshot shares, when there are some ([below](#shared-rows)); `blockKinds`, the kind of the rows of
  each block of the manifest, in its order; `summaryDigests`, the summary digest of each, in its
  order; and `summaryDigest`, the summary digest of the snapshot

A record is a row of a snapshot when its kind is marked `bulk` and has the member `columns`, it is
placed, and none of its texts was written character by character since it was written whole (a text
that keeps the table of its characters, [section 5.6](#56-texts)), whether a writer or an attach
made it and whether its id is of a writer or opaque ([section 3.2](#32-record-ids)), but for a
record of the number 0 ([Appendix A](#appendix-a-blocks-in-the-tabane-format)). A record with such a
text is held in `inlineBulkRecords` with the table of its characters: the columns of a block do not
hold the ids of characters. A text that a `set` of its field wrote whole is such a text after a
replace, which keeps the table of its characters ([section 8.9](#89-replace)). A row holds its
record whole ([schema.md, section 1.5](schema.md#rows-of-a-snapshot)). The rows are in the order of
their parents, by the UTF-8 bytes of their ids with the root first, and under a parent in the order
of its children ([section 5.2](#52-places-and-the-order-of-children)). They are cut into pages and
blocks of rows of one kind: a page and a block may hold rows of many parents, the rows of a parent
after each other, and rows of an attach beside rows a writer made. Where one parent ends and the
next starts does not cut them, so the number of the blocks does not grow with the number of the
parents. A row of a snapshot has its parent and its key with it. The range of a block is from the
parent and the key of its first row to those of its last, in the order of the rows, and the ranges
of the blocks do not overlap: the rows of a parent may go on from one block to the next.
A row does not say which attach it is a row of: that is read from its id and `blockStates`. All this
is of the rows in the blocks of the snapshot. Every record that can be a row of a snapshot is in one
of them or, for some rows of attaches, shared ([below](#shared-rows)), never both: a shared row is
read from a block of an import, which holds no id, parent or key of it.

The summary of a record is its entry in the summary of a state ([section
8.11](#811-the-summary-of-a-state)). The summary digest of a block is the SHA-256 of the canonical
bytes of the list of the summaries of the records of its rows, in their order, in hex. The summary
digest of a snapshot is the SHA-256 of the canonical bytes of `{serial, inlineRecords,
inlineBulkRecords, blockStates, summaryDigests}`, in hex, with the member `sharedRows` as the
manifest holds it when it has one. Neither takes more than one block at a time
to make, and neither is the digest of a block, its name ([section 13.2](#132-blocks)).

An `attach` names a block of an import, never a block of a snapshot: only the manifest names those,
and a sequencer with a store of blocks refuses an attach of one
([section 11.5](#115-taking-a-batch)). The other operations name an attach by its name, the id of
its first record ([section 7.2](#72-blocks)), and a row by its id or by its number among the ids of
that attach ([section 7.6](#76-many-records)), never by a block.

A replica opens a document from the latest snapshot and the batches after it
([section 12](#12-catching-up)). A sequencer that does
not apply the rules stores the snapshots replicas make (`snapshotPut`) as bytes and hands out the
latest. It cannot check them. To a sequencer with the capability `serverOnlySnapshots` a replica
sends none, and the sequencer drops one that comes: the jobs of a server make the snapshots.

#### Shared rows

Many rows of an attach are never written after it. A snapshot need not hold them in a block of its
own: its manifest names them in `sharedRows`, and a replica reads them from the block of the attach,
the block of an import that `blockStates` names. So a snapshot writes the rows that were changed
only, and the documents that attach one block go on sharing it.

`sharedRows` is a list of groups. A group is the rows of one attach whose last writes are the same:

| Member | Value |
| --- | --- |
| `attach` | the name of the attach, one of `blockStates` |
| `rows` | the numbers of the rows in the attach, from 0, as runs `[first, count]`: not empty, each of a `count` of 1 or more, in growing order, and neither overlapping nor next to each other |
| `created` | the revision of what made the rows |
| `replaced` | the last `replace` since. Absent when there was none |
| `deleted` | for rows that are tombstones: the revision of the tombstone |
| `restored` | for rows that were deleted and are not tombstones any more: the restore that is the revision of the tombstone. Never beside `deleted` |

Each of the last four is `[serial, writer, batchNumber]`: the serial and the batch number integers
from 1 to 2^53 - 1, and the writer a writer id ([section 3.1](#31-writer-ids)). A serial may be
after that of the snapshot: the snapshot of a version keeps what the product does not restore
([section 14](#14-versions)). A group has no other member, and none that is null. The groups are in
the order of the UTF-8 bytes of `attach`, then of the number of their first row. No two groups of
an attach have the same four members of revisions, and no row is in two. A snapshot that shares no
row has no `sharedRows`, and a manifest without it shares none.

For instance, the 100,000 rows of an attach of which row 4 was moved since, and is in a block of the
snapshot:

```json
{
  "sharedRows": [
    {
      "attach": "1AAAAAAAAAAAA-1",
      "rows": [[0, 4], [5, 99995]],
      "created": [12, "1AAAAAAAAAAAA", 3]
    }
  ]
}
```

`created` is not read from `blockStates`: the revision of an attach is that of the last `attach` or
`detach` of its name, not of the one that made its rows, once the attach was taken back and made
again.

Row `i` of a group is this record:

- Its id, parent, key, kind and fields are those the attach gives it ([section 7.2](#72-blocks)):
  its fields are those of row `row + i` of the block, and it holds no field when the block has no
  such row, or the row does not read as a record of the kind
- `created` made it. `replaced` is the replace since, and the default revision of its targets
- With `deleted`, it is a tombstone, whose revision is `deleted`. When `deleted` is the same as
  `replaced`, the replace made or left it one, and it has no revision of its own for it. With
  `restored`, it is not a tombstone, and that is the revision of the tombstone, always one of its
  own, the same as `replaced` or `created` or not. With neither, it was never deleted since it was
  made, or since `replaced`
- The elements of its shapes and the characters of its texts have the ids of the writer of the
  attach and the batch 0, never the batch of `created` ([section 3.3](#33-element-ids))
- It has no other revision, and nothing an extension adds to a record

It is live as any row of its attach: the attach is attached, and its containers are live. The rows
of a detached attach may be shared. A replica whose schema does not hold the kind, or holds it
without `columns`, refuses the snapshot, as for a row of a block of a snapshot.

A row may be shared only when the summary of its record ([section
8.11](#811-the-summary-of-a-state)) is that of the record above, whole: its values, its place, its
revisions and what extensions add. That it was written, or not, does not decide: after a replace, a
field merged as `max` or one the product does not restore may hold another value than its row in the
block, with no revision of its own ([section 8.9](#89-replace)). And only when:

- the schema the snapshot is written with marks the kind `bulk`, with `columns`. The records of the
  other kinds are in `inlineRecords`, where a sequencer reads them without a block
  ([section 19.1](#191-the-check-of-the-small-records)), or in `inlineBulkRecords`
- every row its attach counts is a record of the state, or its id is among those an extension keeps
  of the records whose values it gave up ([section 22](#22-extensions)). A `migrate` may have taken
  some away ([section 7.4](#74-the-document))

Which of these rows it shares is the choice of what makes the snapshot: a replica gets the same
state from any. A snapshot made from the one before may keep a row shared without reading it, when
no batch since wrote it and both are of the same major version of the schema; otherwise the
comparison is made again ([section 14](#14-versions)).

A replica refuses a snapshot whose `sharedRows` is not of the form above: null or an empty list, a
group with another member or a null one, groups or runs that are not as the table and the order
say, an `attach` that `blockStates` does not name or whose kind is not `bulk`, a row the attach
does not count, a revision that is not one, or `deleted` beside `restored`. In a group, `replaced`
is not before `created`, nor `deleted` or `restored` before either: the serial of each is that of
the other or a later one, and two of the same serial are the same revision. A row made and deleted
by one batch has a `deleted` that is the same as `created`.

Once it has put in all the rows, a replica checks each attach `sharedRows` names: every row the
attach counts must be there once, as a shared row, a row of a block of the snapshot, a record of
`inlineRecords` or `inlineBulkRecords`, or among the ids an extension keeps of the records whose
values it gave up ([section 22](#22-extensions)). It checks the number of each row, not how many
there are, since a row that is missing and one that is there twice would make up for each other.
When one is missing or there twice, it refuses the snapshot, before it gives up the state it showed:
a document with rows missing is never opened as if it were whole. When the block of a shared row
cannot be fetched, it does as when a block of the snapshot cannot: it never takes the row as one
that holds
no field. The vectors of `vectors/shared-rows.json` give snapshots with shared rows, the states
they are, and snapshots a replica refuses.

### 13.2 Blocks

A block is named by the SHA-256 of its content: its bytes once the parts of its file are
decompressed, without the caches of the file
([Appendix A](#appendix-a-blocks-in-the-tabane-format)). The same name always means the same
content, so a replica may keep a block for good, and two writers of the same rows give the same
name whatever compressor each has and whatever caches each keeps. A block is fetched and stored
outside the stream of messages; the binding is the operator's. A store of blocks:

- keeps for each document the blocks it holds, and hands a block only to a connection that may
  read a document that holds it. A document holds the blocks of its snapshots and those its
  attaches name, attached or not: a snapshot may share the rows of either
  ([section 13.1](#shared-rows)), and a detached attach may be attached again. This protocol says
  only what a document shows: whether the store keeps the bytes of a block once for the documents
  that hold it is the operator's
- checks, when a block is put, that the name is the SHA-256 of the content, and refuses it
  otherwise
- keeps the first file put under a name (another file of the same name has the same content),
  and may replace it with another file of the same name: one that has caches
  ([Appendix A](#appendix-a-blocks-in-the-tabane-format)), or one compressed again. It counts the
  bytes of the caches with those of the content when it limits the bytes it decompresses

Every file a store of blocks hands out is a file of Tabane ([Tabane, section 6][tabane-6-a-file]):
that of a block of rows, that of the manifest of a snapshot ([section 13.1](#131-snapshots)), and
that of any block an extension names. A reader takes the parts out of the file and decompresses
each before it reads the content, and keeps the caches apart. Any writer may compress any part
with zstd, or store it as it is ([Appendix A](#appendix-a-blocks-in-the-tabane-format)), so a
reader decompresses whatever part comes compressed.

A binding over HTTP, for instance: `PUT /documents/{document}/blocks/{name}` puts a file whole
(201 when added, 200 when the document held it, 422 when the content does not have the name),
and `GET` (or `HEAD`) of the same path hands it out with `Cache-Control: private,
max-age=31536000, immutable` and the name as its `ETag`. The credential is the operator's, as on
a connection. An upload that goes on where it stopped is for a later version.

The rows of a block of an import are the records of one kind of the import, whatever their parents,
in the order their writer puts them in: the records of one parent after each other, in the order of
the file they came from ([section 18](#18-imports)). They hold the values of the records only, and
every block of an import holds the same neutral values in place of the ids, the parent and the stem:
the ids of the origin `FZZZZZZZZZZZZ` numbered from 1, the parent of none (the empty string of
Tabane) and the stem `V` ([Appendix A](#appendix-a-blocks-in-the-tabane-format)). A writer cuts the
rows into pages as Tabane does, with the most rows and the most points of a page it sets, then puts
the pages into blocks in their order: a block takes the next page while the bytes of its pages stay
within the most bytes of a block it sets, and a page larger alone is a block of its own. Whether a
block takes a page is decided by the bytes of the page written in that block, after the pages before
it there, with the neutral values of the block (its ids from 1, no parent, the stem `V`). A writer
that sets no size uses that of Tabane. So the same records and the same sizes give the same blocks,
and the same names, wherever they are written. Those of a block of a snapshot are records of one
kind, under as many parents as they have, in the order of [section 13.1](#131-snapshots).

A sequencer without a store of blocks cannot take imports as blocks: the replica sends the
records of an import as batches of `create`, which is slower.

## 14. Versions

A version is a mark on a serial, kept by the product outside the document: a name, a kind and
the serial. The kinds are the product's (for instance named, automatic, and before a
restore). A version needs the snapshot at its serial,
or an earlier snapshot and the batches up to it.

- To look at a version, a replica builds its state from those and shows it read-only, while it
  keeps applying the batches that come
- To restore a version, a server makes the snapshot of the version, keeping what the product does
  not restore (the values a product leaves out of a restore, and the states of the attaches of the
  rows it keeps), and writes one batch with `replace`. The sequencer takes no batches meanwhile
  (`maintenance`). Batches that waited on replicas when the maintenance began, and batches written
  offline before the restore, are sent as they are and applied over the restored document as any
  batch, as batches written offline are ([section 17](#17-offline)): their writer is not asked. What
  the restore took away is kept as tombstones, and the attaches made after the version as detached
  ([section 8.9](#89-replace)), and their writes to it are kept in them but for their moves, which
  are skipped (`notLive`); a write of an element or a character the version does not hold is
  `missing` ([section 8.9](#89-replace))
- The snapshot a server makes to look at or to restore a version before a `migrate` is of the
  major version of the document now: its records are changed as the later `migrate`s changed the
  state ([section 7.4](#74-the-document)). The rules do not read the major version: it is outside
  the state of the document, and a `replace` does not move it
- The snapshot of a version may share rows, as any ([section 13.1](#shared-rows)). One made of the
  records of a snapshot of another major version is made as that of a `migrate` is: every row is
  compared again with the row of its block, read with the schema the new snapshot is written with,
  and the rows are checked as a replica checks them, before the snapshot is used
  ([section 7.4](#74-the-document))
- When versions are kept automatically is the product's. A product that keeps them keeps one
  before and one after the batches of a writer who was offline are applied, so that what they
  wrote over can be brought back from the version before them. Versions are outside the rules,
  so the sequencer may tell these batches by time
- A copy of a document starts from a snapshot with a new document id; the ids of its records do
  not change, and the new document holds the blocks of the snapshot and those its attaches name,
  whether the store puts them again or shares them ([section 13.2](#132-blocks))

## 15. The log

A sequencer keeps the batches it took with what it added. It may keep them in segments of many
batches compressed together; what a replica sees does not change: the batches after a serial, each
with its serial and what the sequencer added. It may give up the batches up to a serial once it
keeps a snapshot at that serial or at a later one, from which the document opens without them, and
once no version needs them ([section 14](#14-versions)). It then answers `reset` to a replica that
needs one of them ([section 12](#12-catching-up)), and refuses for good a batch it can no longer
compare (`unverifiable`, [section 11.5](#115-taking-a-batch)). It gives up the oldest first, so
those it keeps have serials that follow each other, up to the serial of the document. The log is
also the audit trail of a document: who wrote what, when, by which route and with which permission.
Of each batch it refused for good, a sequencer should also keep the head (the writer and the number,
the seen serial, the purpose and the time), who sent it, the reason, the number of the bytes of its
message, and its digest when it read the operations. It should not keep the operations: the replica
keeps the batch for its writer ([section 17](#17-offline)), and what is refused may be of any size
and come any number of times. It need not keep anything of a batch of a connection that may not
write, since anyone may send those to a document that is public. It keeps, with the table of the
writers of a document, the highest batch number it took of each writer, for as long as the document
exists, so that it tells a batch it took even when its log no longer holds it ([section
11.5](#115-taking-a-batch)).

The log should write the operations in the compact form ([section 11.8](#118-the-compact-form))
over one table of the writers of the document, kept with it.

The chain of a log lets its reader find a batch changed after it was kept. Its value before the
first batch is 32 bytes of 0; after each batch it is the SHA-256 of the value before followed by
the canonical bytes of the object of:

| Member | Value |
| --- | --- |
| `serial`, `writer`, `batchNumber`, `seen`, `purpose` | of the batch, the writer as text |
| `acceptedAt` | when the sequencer took it, in milliseconds |
| `time` | the time the writer claimed, when it claimed one |
| `digest` | the digest of the batch ([section 6.1](#61-a-batch-as-its-writer-sends-it)), in hex |
| `user` | `{id, verified}` |
| `route`, `decision` | as the sequencer added them |
| `token` | the id of the token, when there was one |
| the members of an extension | the members the sequencer adds to a batch for an extension, which the document of the extension names, as the sequencer added them, when the batch has them ([section 22](#22-extensions)) |

The chain can be computed again from the batches, so a log keeps its value at the end of each
segment only. A log that gave up its first batches also keeps the value after the last of those. An
operator signs it from time to time to tell later that nothing before changed.

## 16. Presence

Presence is short-lived: it is passed on, never written to the log nor to a snapshot, never a batch.

| Member | Value |
| --- | --- |
| `type` | `presence` |
| `writer` | the writer it is about (set by the sequencer) |
| `user` | who it is (set by the sequencer): `{id, name}` or `{id}`, where `id` is the id of the user and `name` the name the operator shows. The operator may leave `name` out for some receivers |
| `state` | named values, the product's: a cursor, a selection, a shape being drawn, the place of a text cursor as the ids of characters |
| `drags` | named values, the product's: what the writer is dragging |
| `whole` | true when the presence holds everything its writer shows |
| `follows` | the batch the presence is shown after: `{writer, batchNumber}` (set by the replica) |
| `serial` | the serial the presence follows (set by the sequencer) |

- What it holds. `state` and `drags` are objects. Each of their members is a name the product
  chooses and a value of its own (any value but null, nested at most 24 deep, [section
  4](#4-values)). A presence sets the members it names and
  leaves the other members of its writer as they are; a member whose value is null is taken away.
  With `whole`, the members it names are all its writer shows: every other member of that writer, of
  `state` and of `drags`, is taken away. A name in `state` and the same name in `drags` are two
  members. A presence without `whole` that names no member changes nothing
- A writer that shows no member is gone for the others. A presence with `whole` and no member tells
  so; a replica sends it when its user leaves
- Drags are shown, not enforced: a replica shows what the others drag, and lets its writer drag it
  too. Two writers who drag the same target both write it, and the rules settle it as any two writes
  of one target ([section 8.3](#83-writes-of-one-target))
- A drag sends presence while it lasts and writes one batch when it ends
  ([section 10.1](#101-steps))
- Text is written to the document as it is typed, not carried in presence: the state of a writer who
  types holds the ids of the characters of its cursor, and neither the text it types nor the text it
  is composing
- The order with the document. A replica names in `follows` a batch it has sent on its connection,
  when the presence is to be shown after that batch (the end of a drag after the batch that writes
  it); it does not name a batch it holds back. The sequencer passes such a presence on only once it
  has kept that batch ([section 11.5](#115-taking-a-batch)), with the serial of the batch in
  `serial`. While a presence waits, a later presence of its connection that sets one of its members
  waits with it, and the sequencer holds of them, for each member, the last value only; a later
  presence that sets other members is passed on as it comes. A presence with `whole` that comes
  while presences of its connection wait takes their place and waits as they did, for the last of
  the batches they and it name. A presence with `whole` sets every member (it takes away those it
  does not name), so while one waits, every later presence of its connection waits with it. When
  the sequencer refuses the batch for good, it drops the presences that wait for it, and it may
  drop the presences of that connection that wait for a later batch of the same writer too (the
  batches of a writer are taken in the order of their numbers, so those waited for the batch
  refused as well): the replica, told of the refusal, sends its presence again `whole`, and names
  the batch it made again when it made one. A batch refused with `writerInUse` may come again as it
  is, on a later connection ([section 11.5](#115-taking-a-batch)): the refusal drops no presence of
  that connection, whose presences wait for the batch as for any other. A replica shows a presence
  once its confirmed state has reached `serial`, and shows what it showed before until then; while
  it waits, it holds, for each writer and member, the last value only
- What the sequencer holds. For each writer that is connected, the sequencer holds the members it
  shows now and the serial they follow, for as long as its connection lasts. A replica that connects
  is sent the presence of every other writer, each `whole`. The sequencer may send no presence to a
  replica whose `hello` does not name `presence`, and such a replica ignores one it is sent. When
  what a connection may see of a writer changes, the sequencer sends it the presence of that writer
  `whole`, as it may see it now
- When the connection of a writer ends, closed by the rule of [section 11.5](#115-taking-a-batch)
  included, the sequencer takes its members away and tells the others so (a presence with `whole`
  and no member, with the serial of the last batch it kept of that writer or a later one: a replica
  never shows that a writer left before the last batch of that writer). When another connection of
  that writer shows presence, it tells that presence `whole` instead, with the same serial. The
  sequencer tells so by itself: a replica does not send its presence again and again to stay shown.
  A replica that connects again sends its presence `whole`, and forgets the presences of the others
  it held: it is sent them again
- The sequencer decides who sees whose presence (a viewer who is not a member, for instance, may see
  others and not be seen). It must pass the `drags` of every connection that may write to every
  connection that may write and whose `hello` names `presence`, even when it hides their `state`. It
  must not pass on the `drags` of a connection that may not write: such a connection writes no drag
  (a drag writes a batch when it ends), so the sequencer leaves the `drags` out of its presence, and
  a presence of it with `whole` takes away the `drags` it showed. When a connection may no longer
  write, the sequencer takes its `drags` away, those of its presences that wait included (a drag
  taken away after the batch that writes it, the end of a drag, still goes after that batch, or once
  that batch is refused for good), and tells the others so (its presence `whole`, without `drags`);
  when it may write again, the sequencer gives none of them back, and its replica sends its `drags`
  with its next drag
- The values are the product's. The sequencer decides nothing by what they hold: it only counts
  their bytes ([section 11.7](#117-limits)) and tells `state` from `drags`. How deep a value nests is
  for the replica that sends it to keep: neither the sequencer nor a replica that receives it has to
  check it. A replica shows of a presence only what its product can place in the document it has

## 17. Offline

The rules read no clock, so a writer whose clock is wrong changes nothing.

- A replica keeps its waiting batches in a local store until each has its serial, across
  reloads and the end of the client. One instance holds the lock of the store; when an instance
  closes, the next instance that takes the lock sends the batches it left under their own writer
  id (`adopt`)
- When it connects again, it sends its waiting batches again with their numbers; the sequencer
  drops those it has. Then it catches up ([section 12](#12-catching-up))
- The batches written offline have their serials when they arrive, after what others wrote
  meanwhile, so their writes stay ([section 8.3](#83-writes-of-one-target)), but for a write of an
  element or a character that a whole write or a replace took away meanwhile, which is `missing`
  ([section 8.8](#88-shapes)). What others wrote
  meanwhile to the same targets is written over; what they wrote to other targets stays. A
  product that keeps versions automatically keeps them before and after the batches
  ([section 14](#14-versions)), so what was written over can be brought back
- An undo written offline is made from the previous values the history holds, and a restore
  names the batch of the delete it takes back, so an undo is written before the step it takes
  back has a serial. A batch not sent yet is dropped instead. A step whose previous values the
  history does not hold is not taken back ([section 10.3](#103-previous-values))
- A batch skipped whole is never thrown away: it is kept for its writer, who may write it again
  (records made under a parent another writer moved under them meanwhile, which a cycle stops,
  under another one) or export it. So is
  a batch refused for good, and the batches left when the permission was lost or the document
  deleted
- A batch kept for its writer says why, by one of these reasons and no other: a reason that skips a
  batch whole ([section 8.5](#85-checks)), a reason of a refusal for good ([section
  11.6](#116-refusals)), `schema` (a batch waiting when its replica was closed with `schema`,
  written for a major version of the schema the document is not of: [section
  7.4](#74-the-document)), or a reason an extension adds ([section 22](#22-extensions))
- A batch written before a `replace` is not set aside: it is sent as it is and applied over the
  restored document as any other ([section 8.9](#89-replace))
- The credential is taken again on every connection. What a writer did offline is checked
  against its permission when it is sent. The time a batch claims is kept as a claim
- Every id a writer needs (document, writer, record, element, character) is made without the
  sequencer, and everything a replica needs to open a document (a snapshot, its blocks, those its
  attaches name, the batches after it) can be kept on the device, so a document can be made and
  edited fully offline and sent later

## 18. Imports

An import of many records is one batch of the purpose `import`. The replica of the importer:

1. Puts the records of one kind in one list, those of one parent after each other, in the order of
   the file, and gives them the ids of a run of its writer in that order
2. Writes their values into blocks of the Tabane format, of pages and blocks of the sizes the
   product sets, with the neutral values of [section 13.2](#132-blocks): the blocks hold no id,
   parent or key of the records. Only the sizes cut the blocks, and not the parents, so an import of
   many small containers makes no more blocks than one of a single container
3. Puts the file of each block in the store of blocks
4. Writes one batch with an `attach` for each run of rows under one parent in one block: the name of
   the block, the kind, the writer and the run of the ids of the rows, the `row` of the block they
   start at (left out when it is 0), the parent and the key. For each parent it makes a key `K`
   among its children, and the attach `j` of that parent, from 0, has the key `K` followed by the
   suffix of `j` ([section 5.2](#52-places-and-the-order-of-children)), so the attaches keep the
   order of the file and a key can be made between them

For instance, with blocks of 1,000 rows, 600 records of each of three parents, `p`, `q` and `r`, are
two blocks and four attaches: rows 0 to 599 of block 0 under `p`; rows 600 to 999 of block 0, then
rows 0 to 199 of block 1, under `q`; and rows 200 to 799 of block 1 under `r`.

The sequencer takes the batch once the document holds every block (`blockMissing` before). A replica
may read each block once for a batch, however many of its attaches take rows of the block. Taking
the import back is one `detach` per attach, and making it again one `attach` of the same name, with
the same members ([section 8.7](#87-blocks)). A replica that holds the rows of the block (the
importer, or one that kept it) attaches without fetching it. The same blocks may be attached again
under other names, for another copy of the records.

## 19. Requirements and capabilities

A sequencer must:

1. Pass the credential through to its operator, taken again on every connection
2. Give each batch of a document the next serial, keep it, and hand it to every replica in that
   order, with who wrote it (verified, or claimed)
3. Take the batches of each writer in the order of their numbers, drop a batch it has, refuse one
   whose writer and number came with another digest, and refuse for good one it can no longer
   compare
4. Hand out the batches after a serial, or `reset` to a snapshot
5. Store snapshots and hand out the latest
6. Refuse a batch on its own, retryable or not, and keep the connection
7. Make read-only connections, and tell a connection its permission changed
8. Send its limits
9. Send the capabilities it has
10. Say whether `accepted` is durable
11. Keep one connection per writer id
12. Keep with the table of the writers of a document the verified user who wrote the first batch
    of each writer, refuse a connection and the batches of a writer of another user, and refuse a
    batch whose previous writers are not writers of the user of its connection
    ([section 11.5](#115-taking-a-batch))

The capabilities, named in `capabilities`:

| Capability | What it adds |
| --- | --- |
| `rules` | the sequencer checks the small records with the rules and refuses early ([section 19.1](#191-the-check-of-the-small-records)) |
| `blocks` | a store of blocks, for imports in one batch; the sequencer refuses an attach of a block the document does not hold, of a block that is not of an import or holds fewer rows than the `row + count` of the attach, and, when the schema it holds names the kind, of a block that holds a column the kind does not have ([section 11.5](#115-taking-a-batch)) |
| `presence` | it passes presence on, member by member, after the batches it follows, and holds what each writer shows now ([section 16](#16-presence)) |
| `versions` | it marks versions and restores them |
| `notices` | it sends messages of its operator |
| `serverWrites` | servers write batches of their own (jobs, interfaces) |
| `serverOnlySnapshots` | the jobs of a server make the snapshots: a replica sends none, and the sequencer drops a `snapshotPut` ([section 13.1](#131-snapshots)) |
| `textMerge` | the operations of texts ([section 7.5](#75-texts)) |
| `openFromSnapshot` | to a replica of `seen` 0 that named it, it sends only the batches after the snapshot its `welcome` names ([section 12](#12-catching-up)) |

A replica names `openFromSnapshot` in `hello` when it opens a document from the snapshot its
`welcome` names, and a sequencer names it only in the `welcome` of a `hello` that named it
([section 12](#12-catching-up)).

A sequencer that has an extension names it among its capabilities too
([section 22](#22-extensions)). A replica uses only what the sequencer has, and does without the
rest.

### 19.1 The check of the small records

A sequencer with the capability `rules` holds the small records of each document: the records of the
kinds the schema does not mark `bulk` ([schema.md, section 1.1](schema.md#11-a-kind)), and the state
of the attaches. It never holds the bulk records nor the rows of blocks; a kind the schema does not
name is bulk. It builds what it holds from the `inlineRecords` and the `blockStates` of a snapshot
([section 13.1](#131-snapshots)) and the batches after it, and applies every batch to it with the
rules before it gives it a serial:

- An operation on a small record is decided as a replica decides it, and so is the place of any
  record under a small parent
- An operation on a record it does not hold is checked for its form only (the operation and its
  condition are well formed, a new record of a client is in the range of the writer, the fields
  fit the schema, the values fit the limits) and passed. A new id is taken to be free, since a
  writer never uses a number twice
- An operation whose outcome depends on what it does not hold (a parent it does not hold) or on
  a record it doubts is passed. A sequencer that keeps the numbers each writer used may find that a
  `create` of any kind, or an `attach` of a new name, takes a number that was used or that it cannot
  tell unused, as a faulty replica does: whether the id is free then depends on what it does not
  hold
- It refuses a batch (`rules`) only when the rules skip it whole for certain on what it holds.
  When it passes a batch that may still be skipped whole, the small records and attaches the batch
  writes are doubted: they may differ from what the replicas hold, and are decided no more until
  the state is built again from a snapshot

So the check never refuses a batch the rules apply. A sequencer that does not keep the numbers used
is sure of this only as long as no writer uses a number twice: after one did, what it holds may
differ from what the replicas hold, and it may refuse a batch they would apply. The rules of the
bulk records are applied by the replicas, and by the jobs of the server that make snapshots, one
block after another.

## 20. Versions of the protocol

The version of the protocol is `MAJOR.MINOR.PATCH`, and it is in one place: the title of this
document. Its [schema](schema.md), its README and its vectors hold no version of their own and are
of the version of this document. A version published is tagged `vX.Y.Z` in the repository. An
implementation follows a tag, and passes every vector of it ([section 21](#21-conformance)). On a
connection the protocol is named `tsuzuri/MAJOR.MINOR` ([section 11.2](#112-hello)), of the latest
minor version that added a capability: `tsuzuri/1.0` for the versions 1.0 and 1.1. The member
`protocol` of a file of vectors names the form of the file, `tsuzuri/1.0` in every file of the
versions `1.x`: it does not follow the minor version.

- A major version is a change after which replicas that open the same document may come to
  different results, or by which what was right in the version before can no longer be read or
  means another thing. A change of what the rules read, of the members of a batch or of an
  operation, of the kinds of values or of the numbers of the compact form
  ([section 11.8](#118-the-compact-form)), and a new name of a word of the schema, are major
  versions, even behind a capability
- A minor version may add what needs the other side to take part: a new capability
  ([section 19](#19-requirements-and-capabilities)), whose behavior applies only to a peer that
  named it in `hello`, or more of what an extension may add ([section 22](#22-extensions)), which
  applies only to a document whose schema names the extension. It may also change normative text: to
  settle what could be read in two ways or was not said, to allow more, or to ask more of a replica
  or of a sequencer. It may add vectors. The results of the rules and the answers of the vectors
  there were stay the same, and a replica and a sequencer of the two versions still work together,
  within the limits the sequencer has. A sequencer keeps taking the minor versions before its own
- A patch only changes text that is not normative, and changes no answer of the vectors

A new major version comes with the period during which the one before it is still accepted, and
with a way to move the documents and snapshots of the one before. A document moves to a new major
version of its schema by a `migrate` ([section 7.4](#74-the-document)).

The changes of each version are recorded in `CHANGELOG.md`.

## 21. Conformance

An implementation of the rules passes every vector of `vectors/`
([vectors/README.md](../vectors/README.md)): from the batches of a vector, it gives its results, its
state and its digest. The vectors do not cover the exchange of messages, nor what a sequencer refuses
before the rules (a batch whose operation nests more than 28 deep, [section
6.1](#61-a-batch-as-its-writer-sends-it)): a sequencer and a client also follow [section
11](#11-connection) and [section 16](#16-presence), which their own tests check.

## 22. Extensions

An extension adds to this protocol what some products need and others do without. It is a document
of its own, which names the sections of this document it adds to; this document names no extension.
An extension may add:

- Operations ([section 7](#7-operations)), with their checks in the form of
  [Appendix B](#appendix-b-the-order-of-the-checks), and the statuses and reasons of their results
  ([section 8.5](#85-checks), [section 8.10](#810-results)). An operation that writes points of a
  shape checks them against the axes of the shape as [section 8.5](#85-checks) says, before
  whether the record is live
- Rules that read more than the state at the serial before a batch: the batches the sequencer
  still keeps, and what the seen serial and the previous writers of a batch tell of what its
  writer had seen ([section 6.1](#61-a-batch-as-its-writer-sends-it))
- Members of a batch, which the digest of the batch takes
  ([section 6.1](#61-a-batch-as-its-writer-sends-it)), and members the sequencer adds to a batch
  when it takes it ([section 6.2](#62-a-batch-with-its-serial)). The chain of the log takes
  those the document of the extension names ([section 15](#15-the-log))
- Messages ([section 11.4](#114-messages)), under types this protocol does not use
- The numbers of the members it adds, among those the compact form leaves to extensions
  ([section 11.8](#118-the-compact-form))
- Members of a schema ([schema.md](schema.md))
- Members of the summary of a state ([section 8.11](#811-the-summary-of-a-state)) and of the `extra`
  of a snapshot ([section 13.1](#131-snapshots)), under names this protocol does not use
- Cells of a row of a snapshot ([schema.md, section 1.5](schema.md#rows-of-a-snapshot)), under names
  of `$` this protocol does not use
- An operation that gives up the values of records that are not live, and the state of an attach no
  row of which is live. The document of the extension then says in which of its members of the
  summary of a state and of the `extra` of a snapshot the ids of those records are kept, and until
  when; how an operation of this document that names one of them, or such an attach, is answered, in
  the statuses and reasons of [section 8.5](#85-checks) and [section 8.10](#810-results); and how a
  replace brings one back ([section 8.9](#89-replace)). A row whose id is kept so counts as a row
  the snapshot holds ([section 13.1](#shared-rows)). It may skip whole a batch whose seen serial is
  before what it still keeps, with a reason of its own and the index -1
- Reasons for which a replica keeps a batch, or operations of one, for its writer ([section
  17](#17-offline))
- A document that starts from a snapshot at a serial S, in place of the empty document: its first
  batch has the serial S + 1
- A capability that names it ([section 19](#19-requirements-and-capabilities))

An extension has versions as [section 20](#20-versions-of-the-protocol) says, in the title of its
own document. A document that needs an extension names it and its major version in its schema
(`extensions`, [schema.md, section 1](schema.md#1-the-form)), and a replica that does not have
that major version of it does not open the document.

A sequencer that has an extension names its capability in `welcome`, and a replica uses the
extension only when the sequencer names it. A replica that does not use an extension writes with
the operations of this document only. An implementation that does not have an extension takes an
operation of it as one of a type this version does not define (`unsupported`,
[section 8.2](#82-one-operation)).

## Appendix A. Blocks in the Tabane format

The layout of blocks is [Tabane](https://github.com/sakuzu/tabane), a format of rows with a
document and test vectors of its own. This appendix says what the protocol reads of it.

- A block of rows is a run of rows, cut into pages of columns ([Tabane, section
  5][tabane-5-a-block]). Its content is a head and its pages; its file is its content cut into parts
  (the head, then each page), each stored or compressed with zstd on its own, and the caches that
  follow the parts of the pages ([Tabane, section 6][tabane-6-a-file]). Its name is the SHA-256 of
  its content, without the caches, which Tabane calls its digest (the member `digest` of its entry
  in a manifest)
- The manifest of a snapshot is a block whose content is a manifest of Tabane ([Tabane, section
  7][tabane-7-a-manifest]). Its file is that content cut into parts or kept as one, each part
  stored or compressed with zstd on its own, as the file of a block of rows, and its name the
  SHA-256 of that content ([section 13.1](#131-snapshots))
- The ids of the rows are runs of an origin and numbers. The origin of Tabane is the writer id of
  this protocol. A block of an import holds one run of neutral ids, of the origin `FZZZZZZZZZZZZ`
  ([section 3.1](#31-writer-ids)) from 1, one per row, which no reader uses: the ids of its records
  are those its attach gives ([section 7.2](#72-blocks)). Every block of an import uses the same
  numbers of that origin, where Tabane has an origin use a number once ([Tabane, section
  3.1][tabane-31-ids-and-keys]): such a block is never in a manifest and its ids are never read, so
  the reuse is deliberate and harmless. A block of a snapshot holds a run for each stretch of its
  rows whose numbers follow each other, and a run of one row for each row of an opaque id ([section
  3.2](#32-record-ids)), which holds the opaque id as a text id of Tabane. The ranges of ids of the
  manifest name the ids of writers only, and no opaque id: they never tell which block holds a row
  of an opaque id, and how a replica finds it is its own
- A record of the number 0, as `0000000000000-0` of writer 0 ([section 3.1](#31-writer-ids)), is
  never a row: Tabane numbers ids from 1. A snapshot holds it in `inlineRecords` or
  `inlineBulkRecords`, by its kind ([section 13.1](#131-snapshots))
- The places: the rows of each parent of a page, after each other, with their parent, a stem and
  their keys, which follow the stem by their suffixes ([section
  5.2](#52-places-and-the-order-of-children)) or are written key by key ([Tabane, section
  4][tabane-4-a-page]). Every page of a block of an import has one place, of the parent of none (the
  empty string) and the stem `V`, which no reader uses: its records are under the parents of its
  attaches and follow their keys. A block of a snapshot has a place for each parent of the rows of
  each page, and a row has the parent and the key of its record
- The range of a block in the manifest, `keyRange`: the parents of its rows in their order, and the
  keys of its first and last rows ([Tabane, section 7][tabane-7-a-manifest]). The root is the empty
  string. The parents of a block of a snapshot are in the order of the UTF-8 bytes of their ids
  ([section 13.1](#131-snapshots))
- The shared rows of a snapshot ([section 13.1](#shared-rows)) are in the `extra` of its manifest
  only. The manifest does not list the blocks they are read from, and the ids, the ranges and the
  extents it gives are those of the rows of the blocks it lists: a shared row may have its place
  within the range of a block that does not hold it
- The revisions: a revision of Tabane is `[serial, origin, number]`, which is the revision
  `[serial, writer, batchNumber]` of this protocol (the serial, the writer id and the batch number)
- What made the rows: none in a block of an import (its attach made them); in a block of a
  snapshot, runs of `[serial, writer, batchNumber]`
- The deleted rows: none in a block of an import; a bit per row in a block of a snapshot
- The revisions of the cells: none in a block of an import; in a block of a snapshot, the
  revisions of the targets written after their record was made (section 5.5), each a cell name and
  `[serial, writer, batchNumber]`: a field name, `$place`, `$deleted`, `$base` (the replace since),
  `$elements` (the writer and the batch of the ids of the elements of the shape, when they are not
  those of the cell of the field or, without one, of what made the row; its serial is 0),
  `$element.<k>` (the revision of an element a reader sees) and what an extension adds
  ([section 22](#22-extensions))
- The values: the columns of the rows, of the names and kinds the member `columns` of their kind
  gives ([schema.md, section 1.5](schema.md#15-blocks)), and in a block of a snapshot the `value`
  columns `$elementDetails` and `$otherFields` ([schema.md, section
  1.5](schema.md#rows-of-a-snapshot)). The points are never rounded: a block reads back to the same
  float64 bits, and the values to the same values
- The dimensions of a row: the protocol gives them to Tabane with each row. For a field of
  `axes`, they are the axes of its value, and a null of a point is NaN in the row, one for the
  other; a NaN or an infinity in x or y refuses the row, as Tabane keeps the values as they are
  given ([schema.md, section 1.5](schema.md#15-blocks))
- The caches: bytes a product keeps after the part of a page so as not to make them again from
  its rows, under a name it gives (what they hold and how they were made). The rules never read
  them. A product that uses a cache checks it against the rows of its page and makes it
  again when they do not agree. A file of a block may have caches or none: the name of the block
  is the same, so a store of blocks may replace a file with one of the same name that has caches
  ([section 13.2](#132-blocks))

The fields of the record of a row are given by the member `columns` of its kind ([schema.md, section
1.5](schema.md#15-blocks)): which column holds which field, which flags are the opposite of their
field, and which lists of the shapes a row holds closed while a record holds them open. Without a
revision of the cell of the shape or `$elements`, the elements of the shape of a row have the ids
of what made it, and the rows of an import those of the writer of the attach and the batch 0
([section 3.3](#33-element-ids)); a row with `$elementDetails` has the ids that column holds. An
implementation reads and writes them as `vectors/block-rows.json` gives.

## Appendix B. The order of the checks

Every implementation makes the checks of an operation in this order and reports the first that
fails. "The record" means: the id is a string (`invalid`), the record exists (`missing`); for a row
of a selection, the attach exists and counts the row (`missing`, [section 7.6](#76-many-records)).
"Live" means: the record is live, else the operation is applied in the tombstone (`tombstoned`,
[section 8.5](#85-checks)). "The place" means: its form (`invalid`, a key included), then for the
root whether the kind may be there (`parentKind`), else the parent exists (`parentMissing`) and may
hold the kind (`parentKind`). "The shape" means: the field name (`invalid`), the record, the field
merges as a shape (`invalid`), the field is not given to servers (`serverOnly`), then the field
holds a shape (else the rule of [section 8.8](#88-shapes) for an element that is not there). "An
element" means: it is in the shape, else the same rule; it is looked up before any other check of
the element, its list or its points, and one that is not text is `invalid` there. "Against the axes"
means: each point fits the axes of its shape, of the value written for a `create` and a `set`, of
the value the record holds for the operations of vertices and parts, and a point of a field without
`axes` holds no null ([section 8.5](#85-checks)). A value "against its field" means: it is a value,
it nests at most 24 deep ([section 4](#4-values)), and it is of the type and the merge of the field.
"The text" means: the field name (`invalid`), the record, the field merges as text and its value is
a string or absent (`invalid`), the field is not given to servers (`serverOnly`). "A character"
means: it is in the field, else the rule of [section 8.12](#812-texts) for a character that is not
there. "The point", "the points" and "the list" mean their form, when "against the axes" does not
follow ([section 8.2](#82-one-operation)): a NaN or an infinity in one is `invalid` there, before
the shape and the element are looked up.

Before any operation: its form (`invalid`), an operation of a type this version does not define
(`unsupported`), a condition on an operation that takes none (`invalid`). That is the form of every
member, a condition included, but for three, checked only where the table comes to them: the value a
`set`, a `setMany` or a `max` writes, against its field (that the value of a `max` is a finite number
is checked first); a place (that of a `create`, the `parent` and `key` of a `place` and of an
`attach`); and the `element` an operation looks up in a shape. The `element` of an insert is a new
id, not looked up: its form is checked first.

| Operation | Checks, in order |
| --- | --- |
| `create` | the id and its writer, the kind, the form of the fields and each value against its field (`invalid`); the points of each shape value against its axes (`invalid`); the id is free (`exists`); a place for a placed kind and none for another (`notPlaceable`); the place; each field not given to servers (`serverOnly`); the parent is live, else the record is made and not live (`tombstoned`) |
| `set` | the field name (`invalid`); the record; the value against its field (`invalid`); the points of a shape value against its axes (`invalid`); the field not given to servers (`serverOnly`); the same value (`unchanged`); live |
| `place` | the record; the kind is placed and the record has a place (`notPlaceable`); the place; the record and the parent are live (else `notLive`, alone); the same place (`unchanged`); the parent is not the record nor under it (`cycle`) |
| `delete` | the id (`invalid`); the record exists (`missing`); it is not a tombstone (else `unchanged`); live, else it becomes a tombstone (`tombstoned`), or changes nothing (`unchanged`) when an operation before in the batch made a record above it a tombstone or detached the attach of it or of a record above it |
| `restore` | it has a condition, the id (`invalid`); the record exists (`missing`); it is a tombstone (else `unchanged`); the condition |
| `max` | the field name and the number (`invalid`); the record; the field is not a shape and the value fits it (`invalid`); the field not given to servers (`serverOnly`); the value now is a number or absent (`invalid`); it is smaller (else `unchanged`); live |
| `attach` | its form (`invalid`); the kind is placed (`notPlaceable`); for a name attached before: attached now (`exists`), or another `block`, `kind`, `writer`, `first`, `count`, `row`, `parent` or `key` (`invalid`); for a new name: the writer of its ids (`invalid`, unless the batch is of a writer of a server), `first` of 1 or more (`invalid`), no record in its range and no attach of the writer overlapping it (`exists`); the place; the parent is live (else `notLive`, alone) |
| `detach` | the name in `attach` (`invalid`); the attach exists (`missing`); it is attached (else `unchanged`) |
| `vertexMove` | the point (`invalid`); the shape; the element; it is a vertex (`invalid`); the point against the axes of the shape (`invalid`); the same point (`unchanged`); live, and the element is not a tombstone nor under one (else `tombstoned`) |
| `vertexInsert`, `partInsert` | the point or the list, the form of `in`, `after` and `before`, `after` and `before` not both, the id of the writer and batch, the numbers of the new elements at most 2^53 - 1 (`invalid`); the shape; `in` as an element, `after` or `before` as an element, and with none of the three the root holds no element, a tombstone included (else `missing`, alone); the list (`in`) is a part (`invalid`); `after` or `before` is in the list (`invalid`); vertices or parts as the elements of the list are (`invalid`); the value of the field with the new element nests at most 24 deep, the lists above the element counted whether they are tombstones or not (`invalid`); the points against the axes of the shape (`invalid`); the ids are free (`exists`); live, and the list is not a tombstone nor under one (else `tombstoned`) |
| `vertexDelete`, `partDelete` | the shape; the element; not the root and of the right kind (`invalid`); not a tombstone (else `unchanged`); not under one, and live, else it becomes a tombstone (`tombstoned`), or changes nothing (`unchanged`) when an operation before in the batch made a part above it, its record or a record above that a tombstone, or detached the attach of one |
| `vertexRestore`, `partRestore` | it has a condition (`invalid`); the shape; the element; not the root and of the right kind (`invalid`); a tombstone (else `unchanged`); the condition |
| `textInsert` | the text is a non-empty string of Unicode, the form of `after` and `before`, not both there, the id of the writer and batch, the numbers of the new characters at most 2^53 - 1 (`invalid`); the text; `after` or `before` as a character; the ids are free (`exists`); live |
| `textDelete` | the form of the ids (`invalid`); the text; each character; each character that is a tombstone already is `unchanged`; live, else each other character becomes a tombstone (`tombstoned`), or changes nothing (`unchanged`) when an operation before in the batch made its record or a record above it a tombstone, or detached the attach of one |
| `textRestore` | it has a condition, the form of the ids (`invalid`); the text; each character; then for each character in the order of `characters`, it is a tombstone (else `unchanged` for it), and the condition |
| `replace` | the name and a writer of a server (`invalid`) |
| `migrate` | the name, the schema (`{name, version}`) and a writer of a server (`invalid`) |
| `setMany` | the form of the selection and the field name (`invalid`); then for each record in the order of the selection, the rows before the ids, and once for a record named twice, the checks of `set` |
| `deleteMany` | the form of the selection (`invalid`); then for each record in the order of the selection, the rows before the ids, and once for a record named twice, the checks of `delete` |
| `restoreMany` | it has a condition, the form of the selection (`invalid`); then for each record in the order of the selection, the rows before the ids, and once for a record named twice, the record (`missing`); then for each record in that order, it is a tombstone (else `unchanged` for it), and the condition |

An extension gives the checks of the operations it adds in the same form
([section 22](#22-extensions)).

[tabane-2-values]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#2-values
[tabane-21-the-values]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#21-the-values
[tabane-22-canonical-bytes]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#22-canonical-bytes
[tabane-23-the-json-form-of-values]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#23-the-json-form-of-values
[tabane-31-ids-and-keys]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#31-ids-and-keys
[tabane-4-a-page]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#4-a-page
[tabane-5-a-block]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#5-a-block
[tabane-6-a-file]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#6-a-file
[tabane-7-a-manifest]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#7-a-manifest
