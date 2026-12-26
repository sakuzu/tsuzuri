# A guide to Tsuzuri

[日本語](GUIDE.ja.md)

This guide follows one building into a document, through the edits of two writers and an undo, then
gives the ideas behind the protocol. It restates [spec/protocol.md](spec/protocol.md) and
[spec/schema.md](spec/schema.md) and adds no rule of its own: where they seem to differ, those two
are right. For what Tsuzuri is and when to use it, see [README.md](README.md).

## One building, from start to end

The guides of Tabane, Kasane and Tsuzuri follow the same building. This one shows how it comes
into a document, is renamed, is edited by two writers at once, and how one of them takes its edit
back. The batches, their results and the states below were checked by applying them with an
implementation of the rules, the messages by writing them in the compact form and reading them
back, and the name of the block by writing the block with an implementation of Tabane.

### The building and the schema

A source gives the building so.

```json
{"type":"Feature","id":"b1","properties":{"name":"Building 1","height":12.5},"geometry":{"type":"Polygon","coordinates":[[[139.7671,35.6812],[139.7675,35.6812],[139.7675,35.6815],[139.7671,35.6815],[139.7671,35.6812]]]}}
```

The product describes its records in a schema ([schema.md](spec/schema.md)). This one has the form
of the example of [schema.md, section 4](spec/schema.md#4-an-example), with the columns the
[guide of Tabane][tabane-guide] gives the
row of the building.

```json
{
  "name": "example.buildings",
  "version": "1.0",
  "coordinateSystem": "OGC:CRS84",
  "kinds": {
    "settings": { "parents": [] },
    "layer": {
      "parents": ["$root"],
      "fields": { "name": { "type": "string" } }
    },
    "figure": {
      "parents": ["layer"],
      "bulk": true,
      "fields": {
        "geometry": { "type": "object", "merge": "shape", "points": "coordinates" },
        "fid": { "type": "string" }
      },
      "prefixes": { "p.": {} },
      "columns": {
        "geometry": {
          "type": "shape",
          "field": "geometry",
          "name": "type",
          "closedDepth": { "Polygon": 1, "MultiPolygon": 1 }
        },
        "fid": { "type": "value", "field": "fid" },
        "properties": { "type": "struct", "prefix": "p." }
      }
    }
  }
}
```

- `geometry` is merged point by point (`shape`), its points under the key `coordinates`. The rules
  read nothing of `type`: it is a key of the value, written with it
- The id `b1` of the source is not a record id ([section 3.2](spec/protocol.md#32-record-ids)), so
  the building keeps it as the value of the field `fid`, and gets a record id of its own
- The properties are attributes under the prefix `p.`: `p.name` and `p.height`
- `columns` names the columns of the rows of figures
  ([schema.md, section 1.5](spec/schema.md#15-blocks)). `closedDepth` says that a ring of a `Polygon`
  is open in a record and closed in a row: the record of the building has four points, and its row
  the five of the source
- `coordinateSystem` names the system of x and y. The rules do not read it

A server makes the fixed records of a new document in its first batch, with ids of writer 0
([section 3.1](spec/protocol.md#31-writer-ids)): the settings `0000000000000-0` and the layer
`0000000000000-1`, named `Buildings`. That batch has the serial 1. Two writers of clients, A
(`1AAAAAAAAAAAA`) and B (`1BBBBBBBBBBBB`), then open the document. A writer id is 13 characters of
Crockford's base 32, and a client makes its own.

### Connecting

The replica of A sends `hello` first ([section 11.2](spec/protocol.md#112-hello)). `seen` is the
serial it holds, 0 for a replica that holds nothing yet.

```json
{
  "type": "hello",
  "protocol": "tsuzuri/1.0",
  "document": "6f1c2a3e-0000-4000-8000-000000000001",
  "writer": "1AAAAAAAAAAAA",
  "seen": 0,
  "schema": { "name": "example.buildings", "version": "1.0" },
  "capabilities": ["blocks", "presence"],
  "credential": "a token of the operator"
}
```

The sequencer answers `welcome` ([section 11.3](spec/protocol.md#113-welcome)) with the serial of
the document, its capabilities and its limits, then sends the batches after serial 0 in `batches`
([section 12](spec/protocol.md#12-catching-up)).

```json
{
  "type": "welcome",
  "protocol": "tsuzuri/1.0",
  "serial": 1,
  "snapshot": null,
  "capabilities": ["blocks", "presence", "versions"],
  "limits": { "batchBytes": 1048576, "recordBytes": 65536, "records": 0, "presenceBytes": 0 },
  "durable": true,
  "readOnly": false
}
```

A replica of another schema name or another major version is closed. Replicas of different minor
versions of one schema work together. The capability `blocks` says that the sequencer has a store
of blocks, so A can import the building as a block.

### Bringing the building in

An import gives its records the ids of a run of its writer, in the order of the source
([section 18](spec/protocol.md#18-imports)). The building is the first record: its id is the
writer, `-`, and the number 1 in base 32, `1AAAAAAAAAAAA-1`. A needs no one to give it ids, offline
included. The row of the block holds the values of the building only, those of the row the guide
of Tabane writes, under the neutral id that the first row of every block of an import holds,
`FZZZZZZZZZZZZ-1` ([Appendix A](spec/protocol.md#appendix-a-blocks-in-the-tabane-format)).

```json
{
  "id": "FZZZZZZZZZZZZ-1",
  "values": {
    "geometry": {
      "name": "Polygon",
      "depth": 2,
      "points": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7675, 35.6815],
        [139.7671, 35.6815],
        [139.7671, 35.6812]
      ]]
    },
    "fid": "b1",
    "properties": { "name": "Building 1", "height": 12.5 }
  }
}
```

A writes the block of this row with the neutral parent and stem of every block of an import, no
parent and `V` ([section 13.2](spec/protocol.md#132-blocks)), so the same values give the same block
wherever they go. Its name is the SHA-256 of its content,
`3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9`, and A puts its file in the store
of blocks, outside the stream of messages ([section 13.2](spec/protocol.md#132-blocks)). Over HTTP,
for instance, it is
`PUT /documents/6f1c2a3e-0000-4000-8000-000000000001/blocks/3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9`.
The import makes a key under the parent of the records, `V`, and the first attach of that parent
follows it with the suffix of 0, `11` ([section
5.2](spec/protocol.md#52-places-and-the-order-of-children)). Then A sends one batch of the purpose
`import`, with an `attach` for each run of rows under one parent in one block. There is one here,
which puts the records under the parent `0000000000000-1` after the key `V11` ([section
7.2](spec/protocol.md#72-blocks)).

```json
{
  "type": "batch",
  "writer": "1AAAAAAAAAAAA",
  "batchNumber": 1,
  "seen": 1,
  "purpose": "import",
  "operations": [
    {
      "type": "attach",
      "block": "3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9",
      "kind": "figure",
      "writer": "1AAAAAAAAAAAA",
      "first": 1,
      "count": 1,
      "parent": "0000000000000-1",
      "key": "V11"
    }
  ]
}
```

The members of the attach are enough to decide everything but the values of the rows: the ids of the
rows, `writer` from `first`, `count` of them, and their place. The attach is named by the id of its
first record, `1AAAAAAAAAAAA-1`. Its first row is row 0 of the block. Many attaches may share the
rows of one block, each under a parent of its own, and one that starts at another row names it in
the member `row`. The replica of A applies the batch over what it shows at once, then sends it. The
sequencer takes it once the document holds the block, gives it the serial 2, keeps it, and answers A
with `accepted` ([section 11.4](spec/protocol.md#114-messages)).

```json
{ "type": "accepted", "writer": "1AAAAAAAAAAAA", "batchNumber": 1, "serial": 2 }
```

On a connection the messages are in the compact form
([section 11.8](spec/protocol.md#118-the-compact-form)): the members are named by numbers, and
ids are numbers over a table of writers. The batch above is sent as this.

```json
{
  "0": "batch", "10": 0, "11": 1, "12": 1, "13": "import",
  "14": [{
    "0": "attach", "6": [1, 1], "7": "V11", "10": 0, "16": "figure",
    "20": "3e4e0c692c0671bc785902d574c160d3f0f062c8cf2dca0feac87ad2dcfb48b9",
    "21": 1, "22": 1
  }],
  "28": ["1AAAAAAAAAAAA", "0000000000000"]
}
```

`28` (`writers`) adds A and writer 0 to the table of the sender as 0 and 1, so `[1, 1]` is
`0000000000000-1`, and the writer of the attach (`10`) is A.

B receives the batch in `batches`, fetches the block by its name (it may keep it for good, since
the same name always means the same content), and applies the attach: row 0 becomes the record
`1AAAAAAAAAAAA-1` under `0000000000000-1`, with the key `V11` followed by the suffix of row 0,
`V1111`. Its fields come from the columns, and its ring loses the last point. Every replica now
holds this record ([section 8.11](spec/protocol.md#811-the-summary-of-a-state)).

```json
{
  "id": "1AAAAAAAAAAAA-1",
  "kind": "figure",
  "place": { "parent": "0000000000000-1", "key": "V1111" },
  "live": true,
  "fields": {
    "fid": "b1",
    "geometry": {
      "type": "Polygon",
      "coordinates": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7675, 35.6815],
        [139.7671, 35.6815]
      ]]
    },
    "p.height": 12.5,
    "p.name": "Building 1"
  },
  "created": [2, "1AAAAAAAAAAAA", 1],
  "block": "1AAAAAAAAAAAA-1",
  "shapes": {
    "geometry": {
      "root": "list",
      "elements": [
        { "id": "1AAAAAAAAAAAA-0-0", "in": null },
        { "id": "1AAAAAAAAAAAA-0-1", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7671, 35.6812] },
        { "id": "1AAAAAAAAAAAA-0-2", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7675, 35.6812] },
        { "id": "1AAAAAAAAAAAA-0-3", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7675, 35.6815] },
        { "id": "1AAAAAAAAAAAA-0-4", "in": "1AAAAAAAAAAAA-0-0", "point": [139.7671, 35.6815] }
      ]
    }
  }
}
```

A write is `[serial, writer, batchNumber]`, as a revision is: the attach of serial 2 made the
record, and `block` names that attach. The ring and each point of the shape are elements, each with
an element id: the writer, the batch and the number of the element in the walk of the shape
([section 3.3](spec/protocol.md#33-element-ids)). The elements of the rows of an attach have the
writer of the attach and the batch 0. These ids are not stored: every replica gives them in the same
order.

A writer that draws a building by hand writes a `create` instead
([section 7.1](spec/protocol.md#71-records)), with the fields of the record. Its elements then
have the ids of that batch (`1AAAAAAAAAAAA-1-0` and so on), and the record is a row of no attach.

```json
{
  "type": "create",
  "id": "1AAAAAAAAAAAA-1",
  "kind": "figure",
  "place": { "parent": "0000000000000-1", "key": "V1111" },
  "fields": {
    "geometry": {
      "type": "Polygon",
      "coordinates": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7675, 35.6815],
        [139.7671, 35.6815]
      ]]
    },
    "fid": "b1",
    "p.name": "Building 1",
    "p.height": 12.5
  }
}
```

### Renaming it

A writes the new name with `set`. Its second batch has the serial 3, and B receives it in
`batches`, with what the sequencer added to it
([section 6.2](spec/protocol.md#62-a-batch-with-its-serial)).

```json
{
  "type": "batches",
  "batches": [
    {
      "serial": 3,
      "writer": "1AAAAAAAAAAAA",
      "batchNumber": 2,
      "seen": 2,
      "purpose": "edit",
      "operations": [
        { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.name", "value": "Town Hall" }
      ],
      "acceptedAt": 1761400060000,
      "user": { "id": "a@example.com", "verified": true }
    }
  ]
}
```

Every replica applies the batch with the rules and gets the same result, so the sequencer does
not send one ([section 8.10](spec/protocol.md#810-results)). A test vector writes it as
`{"serial": 3, "operations": [{"status": "applied"}]}`. The row in the block does not change: the
record holds the new value and its revision, and a block never changes.

### Two writers at once

A and B have both applied serial 3. A sets the height to 15. B sets it to 14 and moves the third
point of the ring.

```json
{
  "type": "batch",
  "writer": "1AAAAAAAAAAAA",
  "batchNumber": 3,
  "seen": 3,
  "purpose": "edit",
  "operations": [
    { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.height", "value": 15 }
  ]
}
```

```json
{
  "type": "batch",
  "writer": "1BBBBBBBBBBBB",
  "batchNumber": 1,
  "seen": 3,
  "purpose": "edit",
  "operations": [
    { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.height", "value": 14 },
    {
      "type": "vertexMove",
      "id": "1AAAAAAAAAAAA-1",
      "field": "geometry",
      "element": "1AAAAAAAAAAAA-0-3",
      "at": [139.7676, 35.6816]
    }
  ]
}
```

The batch of B reaches the sequencer first and gets the serial 4; the batch of A gets 5. This is
what each replica shows.

- Before either has a serial, A shows the height 15 and B shows 14: each applies its own batch
  ahead ([section 9](spec/protocol.md#9-applying-ahead))
- When serial 4 reaches A, A applies it to its confirmed state, which then holds 14, and applies
  its own waiting batch again over it: A still shows 15, since its batch will have a later serial
- When serial 5 reaches B, B shows 15
- Both show the point moved by B: the height and the point are different targets, and writes of
  different targets all stay

The rules decide by the serials alone ([section 8.3](spec/protocol.md#83-writes-of-one-target)):
both had seen serial 3, but `seen` decides nothing, and neither do the clocks. Both operations of
both batches are `applied`; the results do not tell A or B that another wrote over them.

### Taking it back

A takes back its last step, the height of 15. An undo writes back the value each target of the
step had before it, as a batch of its own ([section 10](spec/protocol.md#10-undo)).

```json
{
  "type": "batch",
  "writer": "1AAAAAAAAAAAA",
  "batchNumber": 4,
  "seen": 5,
  "purpose": "undo",
  "operations": [
    { "type": "set", "id": "1AAAAAAAAAAAA-1", "field": "p.height", "value": 14 }
  ]
}
```

It writes 14, not 12.5. The value before a step is taken from the confirmed state when the
`accepted` of the step comes, and the batch of B had the serial before it
([section 10.1](spec/protocol.md#101-steps)). The undo touches nothing the step did not write: the
name and the point B moved stay. It has the serial 6.

### What every replica holds

After serial 6, every replica holds the record with these fields and revisions; the other
members are as after the attach, but for the moved point.

```json
{
  "fields": {
    "fid": "b1",
    "geometry": {
      "type": "Polygon",
      "coordinates": [[
        [139.7671, 35.6812],
        [139.7675, 35.6812],
        [139.7676, 35.6816],
        [139.7671, 35.6815]
      ]]
    },
    "p.height": 14,
    "p.name": "Town Hall"
  },
  "writes": {
    "p.height": [6, "1AAAAAAAAAAAA", 4],
    "p.name": [3, "1AAAAAAAAAAAA", 2]
  }
}
```

The moved point holds its own revision, `"revision": [4, "1BBBBBBBBBBBB", 1]`, among the elements.
The digest of a state is the SHA-256 of the canonical bytes of its summary, so two replicas
compare their states by one digest. The record can still be written as a row of a block of an
import, which holds its values only: the ids of its elements and the revision of the moved point
are left out ([schema.md, section 1.5](spec/schema.md#15-blocks)). A row of a snapshot holds them.

## The ideas

### Records, fields and the schema

A document is a set of records. A record is an id, a kind, named fields, and for most kinds a
place: a parent and a key among its children ([section 5](spec/protocol.md#5-records)). The schema
names the kinds, where each may be placed, and for each field its type, its merge (`register`,
`max`, `shape` or `text`) and whether only servers write it
([schema.md, section 1](spec/schema.md#1-the-form)). A kind or a field the schema does not name is
kept and synced like any other, so an older replica never drops what a newer one wrote
([schema.md, section 1.3](spec/schema.md#13-what-the-schema-does-not-name)).

A field merged as `shape` is merged point by point: every point and every list below the root is
an element of its own ([section 5.4](spec/protocol.md#54-shapes)). Its member `axes` names the key
of the value that says which of z and m its points have, and what each is measured from
([schema.md, section 1.6](spec/schema.md#16-axes)). The rules check the points against it, and read
no name. A field merged as `text` is merged character by character
([section 5.6](spec/protocol.md#56-texts)).

### Batches and serials

A batch is the unit a writer sends: its writer id, its batch number, the serial it had seen, its
purpose (`edit`, `undo`, `redo`, `import` and others) and its operations
([section 6.1](spec/protocol.md#61-a-batch-as-its-writer-sends-it)). The sequencer gives it the
next serial of the document and adds who wrote it and when
([section 6.2](spec/protocol.md#62-a-batch-with-its-serial)). The operations of a batch are applied
in their order. A check that fails on an operation without a condition skips the whole batch, so a
batch that deletes two records and makes one out of them never deletes them without making it
([section 8.5](spec/protocol.md#85-checks)).

### The later serial stays

Of two writes of one target, the one with the later serial stays, whoever wrote them and whatever
each had seen ([section 8.3](spec/protocol.md#83-writes-of-one-target)). A target is a field, the
place of a record, its tombstone, the state of a block, one element of a shape, or one character of
a text. So two writers who move different points of one shape both keep what they did. No write is
lost without a status: an operation is `applied`, `unchanged`, kept in a tombstone (`tombstoned`), or
skipped for a reason ([section 8.10](spec/protocol.md#810-results)). A move of what is not live is
skipped (`notLive`), and a write of an element that a whole write took away is `missing`.

### Applying ahead

A replica holds two states ([section 9](spec/protocol.md#9-applying-ahead)). The confirmed state is
the batches applied in the order of their serials. The shown state is the confirmed state with the
writer's own waiting batches applied over it. When a batch of another writer comes, the replica
applies it to the confirmed state and makes again only the records it changed that the waiting
batches also write. A replica therefore shows its writer's edit at once. The edit leaves the screen
when its batch is refused, or when what another writer did makes the batch, or an operation of it,
skipped, such as a move of a point of a shape that was written whole meanwhile.

### Undo

An undo takes back the last step of its writer, and only what that step changed
([section 10](spec/protocol.md#10-undo)). It is a batch of its own, written with the operations of
[section 10.2](spec/protocol.md#102-the-operations-of-an-undo): a `set` of the value before, a
`delete` of what the step made, a `restore` of what it deleted. A restore carries a condition that
names the batch of the delete it takes back, `{"revision": {"writer": w, "batchNumber": n}}`, and
holds only when that delete is still the revision of the tombstone
([section 8.4](spec/protocol.md#84-conditions)). The values before a step are held in memory within
a budget the product gives ([section 10.3](spec/protocol.md#103-previous-values)).

### Snapshots and blocks

A snapshot is the state of a document at a serial; a replica opens from the latest snapshot and the
batches after it ([section 13.1](spec/protocol.md#131-snapshots)). A snapshot holds the rows that
were changed in blocks of its own, and may share the other rows of an import: it names them, and
they are read from the block of the import ([section
13.1](spec/protocol.md#shared-rows)). A block is a file of rows named
by the SHA-256 of its content, put in a store of blocks outside the stream of messages ([section
13.2](spec/protocol.md#132-blocks)). An import writes its rows into blocks, cut by their size only,
and sends one batch with an `attach` for each run of rows under one parent in a block; taking it
back is a `detach` of each ([section 18](spec/protocol.md#18-imports)). A block of an import holds
the values of its rows only, and the attach gives them their ids and place, so many attaches may
share the rows of one block, and the same rows may be attached many times ([section
7.2](spec/protocol.md#72-blocks)).

### Versions

A version is a mark on a serial, kept by the product outside the document
([section 14](spec/protocol.md#14-versions)). To restore one, a server writes one batch with
`replace`, which puts back the state of the snapshot of the version
([section 8.9](spec/protocol.md#89-replace)). Batches written before it and applied after it are
applied over the restored document as any other batch.

### Offline

The rules read no clock, and every id a writer needs is made without the sequencer
([section 17](spec/protocol.md#17-offline)). A replica keeps its waiting batches in a local store,
sends them again when it connects, and they get their serials then, after what others wrote
meanwhile: their writes stay. A batch that is skipped whole or refused for good is never thrown
away; it is kept for its writer.

### Extensions

An extension adds what some products need and others do without ([section
22](spec/protocol.md#22-extensions)). It is a document of its own that names the sections of this
protocol it adds to: operations with their checks, rules that read more than the state before a
batch, members of batches and of the schema, numbers of the compact form, and a capability. A
replica uses an extension only when the sequencer names its capability in `welcome`; without it, it
writes with the operations of the protocol only.

## The building in the vectors

The scenes of the building have vectors of their own: `block-attach-order` (the ids and keys of the
rows of a block), `block-rows-of-two-parents` (two attaches that share the rows of a block),
`block-shape-rows` (the element ids of a row, and a point moved in it), `import-polygon` of
`block-rows.json` (a row read as a record and a record written as a row, the ring closed in the
row), `seen-later-stays` (two writes of one field), `shape-different-points` (points of one shape
moved by several writers), `undo-set-after-other` (an undo writes over a later write of another
writer) and `offline-later-stays` (a batch written offline).

## What each section holds

Of [spec/protocol.md](spec/protocol.md), the protocol, and [spec/schema.md](spec/schema.md), the
schema, in order.

- [1. Overview](spec/protocol.md#1-overview) says what the protocol does and what it leaves out
- [2. Terms](spec/protocol.md#2-terms) is the glossary, one word for one thing
- [3. Identifiers](spec/protocol.md#3-identifiers) gives the forms of writer ids, record ids,
  element and character ids, batch numbers and document ids
- [4. Values](spec/protocol.md#4-values) takes the values of Tabane, and says what a reference is
- [5. Records](spec/protocol.md#5-records) describes a record, places and keys, containers,
  shapes, revisions and texts
- [6. Batches](spec/protocol.md#6-batches) gives the members of a batch, its digest, and what the
  sequencer adds
- [7. Operations](spec/protocol.md#7-operations) lists the operations of records, blocks, shapes,
  the document, texts and many records, with their members and targets
- [8. The rules](spec/protocol.md#8-the-rules) is how a batch is applied: the order, one
  operation, writes of one target, conditions, checks, delete and restore, blocks, shapes,
  replace, results, the summary of a state, texts, many records
- [9. Applying ahead](spec/protocol.md#9-applying-ahead) describes the confirmed state and the
  shown state
- [10. Undo](spec/protocol.md#10-undo) describes steps, the operations of an undo, and the values
  before a step
- [11. Connection](spec/protocol.md#11-connection) gives the transport, `hello`, `welcome`, the
  other messages, how a sequencer takes a batch, refusals, limits and the compact form
- [12. Catching up](spec/protocol.md#12-catching-up) describes `catchUp` and `reset`
- [13. Snapshots and blocks](spec/protocol.md#13-snapshots-and-blocks) describes snapshots, blocks
  and a store of blocks, with a binding over HTTP
- [14. Versions](spec/protocol.md#14-versions) says how a version is looked at and restored, and
  how a document is copied
- [15. The log](spec/protocol.md#15-the-log) says what a sequencer keeps, and gives the chain of
  its digests
- [16. Presence](spec/protocol.md#16-presence) describes presence: named values, passed on and
  never written to the log
- [17. Offline](spec/protocol.md#17-offline) describes the local store, sending again, and what is
  kept for a writer
- [18. Imports](spec/protocol.md#18-imports) says how an import becomes blocks and one batch of
  `attach`
- [19. Requirements and capabilities](spec/protocol.md#19-requirements-and-capabilities) lists
  what a sequencer must do and its capabilities, and gives the check of the small records
- [20. Versions of the protocol](spec/protocol.md#20-versions-of-the-protocol) says where the
  version is, and what a major, a minor and a patch version may change
- [21. Conformance](spec/protocol.md#21-conformance) says what an implementation passes
- [22. Extensions](spec/protocol.md#22-extensions) says what an extension may add
- [Appendix A](spec/protocol.md#appendix-a-blocks-in-the-tabane-format) says what the protocol
  reads of a block of Tabane
- [Appendix B](spec/protocol.md#appendix-b-the-order-of-the-checks) gives the order of the checks
  of every operation, so that every implementation gives the same reason
- [Section 1 of schema.md](spec/schema.md#1-the-form) describes a schema, a kind, a field, what the
  schema does not name, its versions, the columns of blocks and the axes
- [Section 2 of schema.md](spec/schema.md#2-merges) describes the merges
- [Section 3 of schema.md](spec/schema.md#3-what-the-rules-read) says what the rules read of a
  schema
- [Section 4 of schema.md](spec/schema.md#4-an-example) is the example, which the vectors use

[tabane-guide]: https://github.com/sakuzu/tabane/blob/main/GUIDE.md#one-building-from-a-value-to-a-file
