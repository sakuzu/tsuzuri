# Changelog

All notable changes to the Tsuzuri protocol, its schema and its test vectors are recorded here. This
file follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The versions are those of the
protocol ([section 20](spec/protocol.md#20-versions-of-the-protocol)), apart from the versions of
its implementations, and each version published is tagged `vX.Y.Z`.

## [1.1.0] - 2026-12-31

A minor version: what an extension may add grew, and places of the specification were made clear. The
rules give the same results as in 1.0.0. The messages are the same too, and on a connection the
protocol is still named `tsuzuri/1.0` (section 20). An author of a sequencer reads what is asked,
allowed and made clear below.

- An extension may give up the values of the records that are not live, and the state of the attaches
  no row of which is live, and say how what names them is answered (section 22). A row whose id the
  extension keeps counts as there when a replica checks the rows of an attach, and when a snapshot
  shares the others (section 13.1)
- An extension may skip whole a batch written over a state older than what it keeps, add reasons for
  which a batch is kept for its writer (section 17), and start a document from a snapshot at a serial
  (section 22)

### Changed

- A minor version may change normative text, as this one does, as long as the results of the rules
  and the answers of the vectors stay the same (section 20). Before, no number was said for such a
  change
- When a sequencer may give up the oldest batches of its log is said (section 15). What it answers
  then was in sections 11.5 and 12 already
- A replica whose batch is refused with `writerInUse` may connect again once under the same writer
  id before it makes a new one (sections 11.5 and 11.6). The batch may then come again as it is, and
  the presences of the later connection that wait for it are passed on (section 16). What a sequencer
  answers, and the messages, are as before. A sequencer that remembers the batches it refused, to
  drop the presences that follow them, forgets them with the connection they came on. One that does
  not drops a presence that follows a batch taken after such a refusal: the others see it with the
  next presence of that writer
- A replica that sees, among the batches it is sent, one another instance wrote under its writer id
  may make a new writer id at once, as after `collision`, without sending a batch first (section
  11.5)

Places of the specification that could be read in two ways, or that said nothing. No result of the
rules, no message and no vector there was changes.

Made clear:

- The order in which a sequencer answers a batch: a batch the log holds, sent again, is `accepted`
  whatever its connection may do now (section 11.5). A sequencer that looked at the writer of the
  connection before the log answers `writerInUse` where it should answer `accepted`, `collision` or
  `unverifiable`
- A batch that holds a member under a number the sequencer does not know is refused (`invalid`),
  never kept without that member (section 11.8)
- The form of a place, whether the value of a `set`, a `setMany` or a `max` fits its field, and the
  form of an `element` looked up in a shape are checked after the record is looked up, and the form
  of every other member before (section 8.2 and Appendix B)
- The number of a member has 9 digits at most (section 11.8)
- A text frame holds no message (section 11.1)
- The step that answers a batch out of its order (`outOfOrder`) comes before the comparison with the
  log, and `busy`, `maintenance` and `invalid` may come at any step (section 11.5)
- A replica takes a new connection to be out of maintenance until it is told, a sequencer may refuse
  a batch with `maintenance` without the message, and it still takes the batches of the job the
  maintenance is for (section 11.4)
- A sequencer that checks the small records and does not keep the numbers each writer used may refuse
  a batch the rules apply, after a faulty writer used a number twice (section 19.1)

Added:

- The vector `check-missing-place`: a move of a record that was never made to a place whose key is
  malformed is `missing`

Allowed:

- The `drags` need not go to a replica whose `hello` does not name `presence` (section 16)
- The check of the small records may pass and doubt a batch that takes an id its writer may have
  used before (section 19.1)
- A sequencer may close a connection whose `hello` is of more than 16 KiB with `invalid`, which is
  not retryable. 1.0.0 had no such bound: a replica of any version whose credential is long, or that
  adopts about 1,000 writers or more, may be closed so. A replica should keep its `hello` within it
  (section 11.2)
- A sequencer may answer a batch of a connection that may not write without reading its operations,
  unless the writer belongs to the verified user of the connection. A batch the log holds is then
  `unverifiable`, not `accepted` (sections 11.5 and 11.6)
- A sequencer may bound the writers a connection that may not write adds to its table. It refuses the
  batch over the bound with `readOnly` and closes the connection with `behind` (sections 11.4, 11.5
  and 11.8)

Asked of an implementation:

- A log that gave up its first batches keeps the value of the chain of digests after the last of
  those (section 15)
- A sequencer that keeps the batches it refused for good keeps their head, who sent them, the reason,
  the number of their bytes and their digest, and not their operations. It need not keep those of a
  connection that may not write (section 15)
- A sequencer that tells its replicas of a maintenance tells it also to those it welcomes meanwhile,
  and tells its end to every connection it told (section 11.4)
- A replica should send nothing but its `hello` before `welcome`. A sequencer that receives a batch
  before then keeps it until after `welcome` or refuses it not for good, and sends nothing else but
  `closing` before `welcome` (section 11.3)

## [1.0.0] - 2026-12-26

The first version. The same batches give the same document for as long as the major version is 1.

### Added

What the protocol holds:

- Documents of records: a kind, named fields, and a place under a parent, in the order of a key
  (section 5). The values are those of Tabane (section 4)
- Batches of operations on records, on shapes point by point, on texts character by character, on
  many records at once, and on blocks of rows (sections 6 and 7)
- The rules that apply the batches in the order of one serial, with the result of every operation,
  and a summary and a digest of the state (section 8)
- The state a writer is shown before its batches have their serials (section 9), and its undo
  (section 10)
- The messages of a connection and their compact form (section 11), and how a replica catches up
  (section 12)
- Snapshots, whose rows may be those of the imports, and a store of blocks named by their content
  (section 13)
- Versions of a document (section 14), the log and the chain of its digests (section 15), presence
  (section 16), work offline (section 17) and imports (section 18)
- What a sequencer must do, and its capabilities (section 19), and what an extension may add
  (section 22)
- The schema: the kinds and their parents, the fields with their types and merges, the columns of
  blocks, and the axes of points ([spec/schema.md](spec/schema.md))
- Test vectors of the rules, of keys, of rows, of the files of a store of blocks and of the compact
  form ([vectors/](vectors/README.md))

What it leaves to the user:

- The meaning of the records, of the numbers of a point and of a credential
- Where versions, comments, titles and permissions are kept

### Limits

- The vectors do not cover the exchange of messages between a sequencer and a client (section 21)
- An upload of a block that stopped begins again from the start (section 13.2)
