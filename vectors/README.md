# Test vectors

Every implementation of the rules of the [Tsuzuri protocol](../spec/protocol.md) passes these
files. They are the reference for any implementation: an implementation reads them and never
writes them, and they change only with the protocol
([CONTRIBUTING.md](../CONTRIBUTING.md) says where a change starts). They have no version of their
own: they are of the version in the title of the protocol
([protocol.md, section 20](../spec/protocol.md#20-versions-of-the-protocol)), and an implementation
passes every one of them at the tag it follows. The member `protocol` of each file names the form of
the file, `tsuzuri/1.0` in every file.

The case `opaque-id` of `snapshot` of `block-rows.json` gives a row of an opaque id, which a block
holds as a text id of Tabane. Text ids are in the text of Tabane
([protocol.md, Appendix A](../spec/protocol.md#appendix-a-blocks-in-the-tabane-format)): an
implementation that writes such rows into blocks needs a Tabane that follows it.

The scenarios `axes-*` give what the text of the axes says of the operations of the rules, and the
cases `axes-*` of `block-rows.json` what it says of the rows of blocks, both on the schema
`schemas/axes.json`.

## Files

- `schemas/`: the schemas the vectors use. `drawing.json` is the example of
  [schema.md](../spec/schema.md#4-an-example), and `drawing-1.1.json` its minor version 1.1.
  `features.json` gives the columns of a block every kind of column, a flag that is the opposite of
  its field, a column of the other keys of a shape, and columns that are not of shapes for fields
  that are. `plane.json` and `space-time.json` are
  documents of shapes whose values are the nested lists of their points, without a name: points of
  two numbers on a plane, and of four numbers (x, y, z, t) in space and time, of a field without
  `axes`, whose points may carry values of the product's own ([schema.md, section
  1.6](../spec/schema.md#16-axes)). `axes.json` is a document of shapes whose values are objects
  that name their axes, beside a field of shapes without `axes`. `figures.json` is a document of
  figures at the root, in layers and in groups
- `rules/`: one file per scenario of the rules
- `keys.json`: the suffixes of the keys of rows, and keys in their order
- `block-rows.json`: rows of blocks read as records, records written as rows, and what each refuses
  ([schema.md, section 1.5](../spec/schema.md#15-blocks)). A case of `read` gives the schema, the
  kind, where the row is (`rowPlace`: `id`, the id its attach gives the record of a row of a block
  of an import, whose row holds a neutral id `FZZZZZZZZZZZZ-n`, and null for a row of a snapshot,
  which holds the id of its record; its parent, its key, the writer of the attach, what added the
  attach, the name of the attach), the row, its fields and its record (a record of a summary,
  without `live`). A case of `refused` gives a row and the reason it cannot be a record. A case of
  `write` gives a record and its row of a block of an import (its values only), or the reason it
  cannot be one. A case of `snapshot` gives the same for a row of a snapshot, which has its `key`
  and holds a record whole: a record `write` refuses for what no column holds, as
  `field-not-a-column`, is a row there, and one whose shape was changed point by point, as
  `edited-point-by-point`, keeps there the ids of its elements ([protocol.md, section
  13.1](../spec/protocol.md#131-snapshots)). A row is as the vectors of Tabane write it: its `id`,
  `deleted` (when it is), `created`, `revisions` and `values`, the values by the names of their
  columns: a shape is `{name, depth, points}`, a flag `true`, a value of a `value` column the value,
  a value of a `struct` column an object. A row of a shape also has its `dimensions`, those of the
  page it is read from (`read` and `refused`) or those it is written with, and each of its points
  that many values, NaN where it has none (a row of `refused` may break this on purpose). In a row,
  a number that is not finite is `{"$f64": its bits in hex}`, and a value of another kind than JSON
  has (a date, a reference) is its JSON form. The cases `multi-polygon-edited` and `point-root` of
  `snapshot` show what an extension adds ([protocol.md, section
  22](../spec/protocol.md#22-extensions)) by an example extension that only these cases use: it adds
  to the summary of a shape the member `example`, revisions by names, and a row of a snapshot holds
  each as the cell `$example.<name>`. A case of `importBlocks` gives the schema, the kind, the
  records of that kind of an import (`records`, each the fields of a record as the rules hold them),
  the sizes a writer sets (`sizes`: `targetRows` and `targetVertices`, the most rows and the most
  points of a page, and `targetBytes`, the most bytes of a block), and the blocks they are written
  into with the neutral values of the blocks of an import (`blocks`): the number of the rows of each
  block (`rows`) and its name (`name`) ([protocol.md, section 13.2](../spec/protocol.md#132-blocks))
- `shared-rows.json`: snapshots that share rows of the blocks of their attaches ([protocol.md,
  section 13.1](../spec/protocol.md#shared-rows)). A case of `open` gives the schema; the rows of
  each block of an import, by the name the attaches give it (`importBlocks`, a name in place of a
  digest); the blocks of the snapshot, in the order of its manifest (`snapshotBlocks`: the kind and
  the rows of each); the `extra` of the manifest, whole (`extra`); and the state the snapshot is
  (`state`), with its digest (`digest`), as in a vector of the rules. The rows are written as those
  of `block-rows.json`; one of a block of an import has its `values`, and the `dimensions` of its
  shape, only, and one of a block of a snapshot has its `parent` too. A reader that opens the
  snapshot has that state, and the summary digest it makes of the snapshot is the `summaryDigest` of
  `extra`. A case of `refused` gives a snapshot a reader refuses: that of the case of `open` named
  `from`, with the members of its `extra` in place of those of that case, and its `snapshotBlocks`
  in place of those of that case when it has them. Its digests are those of what it holds, so they
  are not why it is refused. `at` says when: `manifest` when it is read from the manifest and the
  schema alone, `rows` when all the rows are put in
- `compact.json`: messages in the readable form and in the compact form (members named by
  numbers, ids as numbers over the table of the writers of their sender:
  [protocol.md, section 11.8](../spec/protocol.md#118-the-compact-form)), each case the messages
  one side sends in order from an empty table, with the bytes of each, and forms of operations
  every reader refuses. The compact form, and the operations of the forms refused, are in the
  JSON form of values of Tabane: the lists of a selection written as bytes are
  `{"$bytes": base64}`
- `batch-digests.json`: batches in the readable form with the digest of each
  ([protocol.md, section 6.1](../spec/protocol.md#61-a-batch-as-its-writer-sends-it)). A case gives
  the batch as its writer sends it, `time` included, `digested`, the canonical bytes the digest is
  taken of in hex (the object of its members but `time`), and `digest`, their SHA-256 in hex
- `store-files.json`: the files of the store of blocks
  ([protocol.md, section 13.2](../spec/protocol.md#132-blocks), and
  [Appendix A](../spec/protocol.md#appendix-a-blocks-in-the-tabane-format)): the manifest of a
  snapshot and the blocks of its rows, each a file of Tabane whose parts may be compressed with
  zstd, named by the SHA-256 of its content. It holds the document the files are made of
  (`schema`, `batches`), what decides the files of the compaction (`compaction`: `partBytes` and
  `blockBytes`, the most bytes of a part of the rows and of the content of a block, and
  `snapshots`, the snapshots made in order, here one of all the batches), and the files (`files`).
  A file has its name, what it holds (`content`: `manifest` or `block`), who wrote it (`origin`),
  the methods of its parts in order (`parts`: `stored` or `zstd`), what a reader reads of it
  (`read`), and its bytes in hex, in lower case (`file`), as in `batch-digests.json`. The origin
  `server` is the compaction of a server in Go, whose zstd is that of the Tabane library in Go at
  its default level, with one encoder and a window of `blockBytes` (version 1.19.1 of the zstd of
  klauspost/compress, through the Tabane library; every content here is smaller than the window,
  so the window does not change these bytes). The origin `tabane-go` is a
  form that server does not write, made with the function `Pack` of the Tabane library in Go at
  its default options, of `compress`, the ends of the parts (`partEnds`) and the caches
  (`caches`: the part each follows, its name, how it is stored and its content in hex) given to
  it: a manifest whose part is not compressed, and a block with caches. A reader takes the parts
  out of each file, decompresses them and reads the content. What it reads of a manifest is its
  `serial`, its `summaryDigest`, its blocks (`name`, `kind`, `summaryDigest`) and the members of
  its `extra` the protocol does not use (`extra`); of a block of rows, the manifest it is of
  (`snapshot`), the number of its rows (`rows`), the summary digest the manifest gives it, which
  its rows read into the state of that manifest give again, and the caches of the file. Two files
  of one content have one name, whatever the compressor and the caches. The bytes of a zstd part
  are those of that compressor: another gives other bytes of the same content, which a reader
  reads the same. The `extra` of the manifest holds `targetChanges`, a member an extension adds
  ([section 22](../spec/protocol.md#22-extensions) lets an extension add members of the `extra`
  of a snapshot under names this protocol does not use): the server writes it in every manifest,
  and a reader that does not know it keeps it
- `store-files-parents.json`: the same, of a snapshot of rows of many parents. It has rows at the
  root, which come first, a page of rows of more than three parents, and a group whose rows go on
  in the next block. The parents are in the order of their ids, and not of their places

## A vector of the rules

| Member | Value |
| --- | --- |
| `protocol` | the form of the file, the same in every file (above) |
| `name` | the name of the scenario (the name of the file) |
| `description` | what it shows |
| `schema` | the name of a file of `schemas/` |
| `blocks` | optional: the rows of each block, by name, each row as the values of its fields |
| `snapshots` | optional: the snapshots a `replace` or a `migrate` names, each a summary of a state |
| `batches` | the batches, with their serials from 1, in order |
| `results` | the result of each batch |
| `state` | the summary of the state after the last batch |
| `digest` | the SHA-256 of the canonical bytes of `state`, in hex |

To run a vector, start from the empty state and apply each batch of `batches` with the rules. The
result of each batch must be the one in `results`, and the summary of the state after the last
batch must be `state`, with the digest `digest`. Loading `state` as a snapshot must give `state`
again.

A `migrate` of a vector moves the document to a new major version of its schema that changes no
kind and no field ([protocol.md, section 7.4](../spec/protocol.md#74-the-document)): its snapshot
holds the records as they are, and the batches after it are read with the schema the vector names.
So does the snapshot of a version before a `migrate` that a `replace` names.

A result is `{"serial", "operations"}` with one entry per operation, or `{"serial", "skipped":
{"reason", "operation"}, "operations": []}` for a batch skipped whole (`operation` is the index of
the operation). An entry is `{"status"}`, and that of a `textRestore` and of a `restoreMany`
`{"status", "lost"}`, where `lost` is the ids of the characters, or of the records, whose condition
did not hold, in the order of the `characters` or of the selection of the operation
([protocol.md, section 8.10](../spec/protocol.md#810-results)).
A revision is `[serial, writer, batchNumber]`. The batches are in the readable form.

Values are written in their JSON form
([Tabane, section 2.3][tabane-23-the-json-form-of-values]): a value of
a kind JSON has not is
`{"$bigint": text}`, `{"$decimal": text}`, `{"$bytes": base64}`, `{"$date": text}`,
`{"$time": text}`, `{"$datetime": text}`, `{"$duration": text}` or `{"$reference": id}`, and NaN,
the infinities and -0 are `{"$number": text}`. The JSON form is read over the whole file: no
member of the structure of a vector is an object of one of those keys. Numbers are the values of
the protocol: an implementation that reads them must keep an integer of up to 2^53 - 1 exact, and
must not tell `1` from `1.0`.

## Scenarios

The names say what they cover:

- `seen-*`: writes of one target by writers who had seen each other's writes, or had not: the
  later serial stays
- `check-*`: the checks that skip a batch whole, the writes of what is not live, kept in the
  tombstone, and the moves of what is not live or to where is not, skipped alone
- `delete-*`: delete, restore and containers
- `undo-*`: undo and redo, written back as values, and the conditions of the restores
- `ids-*`: ids that collide, and the numbers of element and character ids, at most 2^53 - 1
- `block-*`: attach and detach, the rows that stay, one block attached under the names of two
  attaches, and attaches of other parents that share the rows of one block (`row`)
- `offline-*`: batches written offline, and after a replace
- `axes-*`: the points every operation writes, checked against the axes of their shape
- `shape-*`: shapes merged point by point
- `text-*`: texts merged character by character: characters added at the same place by two
  writers, runs typed at once, code points, tombstones that keep their place, deletes and
  restores of characters, the characters a whole write or a replace takes away, and their checks.
  The summary of a record holds in the member `texts`, by field, the table of the characters of a
  text that keeps one ([protocol.md, section 5.6](../spec/protocol.md#56-texts)): `characters`, every
  character in its order, tombstones included, each `{id, text}` with `deleted` when it is a
  tombstone, `created` when another write than the whole write of the field added it, and
  `revision` when it was deleted or brought back since. After a replace, the characters it puts
  back have neither `created` nor `revision`, whatever added them: the replace is their last write
  ([protocol.md, section 8.9](../spec/protocol.md#89-replace)). A text a `set` wrote whole keeps
  its table after a replace, and an empty one (`""`) keeps none
- `set-many-*`: the operation of many records, a `set` of each record of its selection: rows of
  blocks and other records, their checks in their order, records that are not live, the writes of
  the same fields by others, and its undo
- `delete-many-*`: the operations of many records that delete and bring back, a `delete` and a
  `restore` of each record of their selection: rows of blocks and other records, a record named
  twice, the records of a selection one after another (a container before what is in it), the
  records a `restoreMany` cannot bring back (`lost`), and their checks
- `plane-*`, `space-time-*`: the operations of points on the shapes of `plane.json` and
  `space-time.json`, every point kept bit for bit. Most have the outcomes of the `shape-*`
  scenarios; `*-undo-move`, `*-undo-move-over-other` and `*-restore-point` undo a move and a
  delete of a point with the operations of
  [protocol.md, section 10.2](../spec/protocol.md#102-the-operations-of-an-undo): a move to the
  position before without a condition, and a `vertexRestore` with one
- `values-*`: values of the kinds JSON has not, NaN and the infinities
- `schema-*`: minor versions of a schema
- `names-*`: kinds and fields named like the members of objects in some languages
- `migrate-*`: a move to a new major version of the schema, under which every target keeps the
  revision its snapshot holds
- `max-*`, `replace-*`, `order-*`: the rest

[tabane-23-the-json-form-of-values]: https://github.com/sakuzu/tabane/blob/main/SPEC.md#23-the-json-form-of-values
