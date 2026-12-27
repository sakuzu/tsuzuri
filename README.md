# Tsuzuri

[日本語](README.ja.md)

Tsuzuri is a protocol that keeps a document in sync between many writers. A server gives every
change one number, in one order, and every copy of the document applies the changes in that order
with the same rules.

- Every copy that applied the same changes holds the same document, bit for bit. One digest tells
  whether two copies agree
- A writer sees its own edits at once, and edits offline: the changes wait, and are sent later
- Of two writes to the same field, the later one stays. Writes to different fields, and to different
  points of one shape, all stay
- An undo takes back what its writer did, and leaves what others wrote to other fields and points
- Many records come in as one file of rows, named by the SHA-256 of its content, and one short
  message that attaches it

This repository holds the specification and the test vectors. The implementation of the client is
[tsuzuri-client-ts](https://github.com/sakuzu/tsuzuri-client-ts): TypeScript,
`@sakuzu/tsuzuri-client` on npm. There is also an implementation in Go, which is not public.

## How it works

```text
 writer A                      sequencer                      writer B
┌───────────┐   batch      ┌───────────────┐   batches    ┌───────────┐
│  replica  │ ───────────▶ │ numbers them  │ ───────────▶ │  replica  │
│ confirmed │              │ 1, 2, 3, ...  │              │ confirmed │
│   shown   │ ◀─────────── │ and keeps     │ ◀─────────── │   shown   │
└───────────┘  accepted, 4 │ them          │   batch      └───────────┘
      │                    └───────────────┘                    ▲
      │ a block of rows    ┌───────────────┐    the block       │
      └──────────────────▶ │ store of      │ ───────────────────┘
                           │ blocks        │
                           └───────────────┘
```

A document is a set of records. A record has an id, a kind and named fields. You name the kinds and
the fields in a schema, and say how each field merges: as one value, as the largest number, point by
point, or character by character.

- A writer sends its changes in batches of operations, such as `create`, `set`, `vertexMove` and
  `delete`
- The sequencer gives each batch of a document the next serial (1, 2, 3 and so on), keeps it, and
  hands it to every replica in that order. It need not know the rules
- A replica applies the batches in the order of their serials. The rules read the state, the batch
  and the schema, and nothing else: no clock, no configuration, no lock
- A replica also holds the state it shows: the confirmed one, with the writer's own waiting batches
  applied over it

## When to use it

Tsuzuri fits when:

- several people edit one document of many records at the same time, such as a drawing, a plan or a
  board
- the edits must show at once, and go on without a connection
- the records carry shapes, and two people may move points of one shape
- a document takes in many thousands of records at once
- you can run a server that orders the changes

Something else fits better when:

- the copies talk to each other with no server between them, or a text with its formatting is the
  document. Use a CRDT such as [Yjs](https://github.com/yjs/yjs) or
  [Automerge](https://automerge.org/)
- one person at a time edits. Save the document whole
- the rows are only read, or are written by your server alone. A database, or files of
  [Tabane](https://github.com/sakuzu/tabane), are enough
- you want a service that is ready to run. There is no public server of Tsuzuri: you write the
  sequencer and the store of blocks, or have your server speak the protocol.
  [Writing a server](https://github.com/sakuzu/tsuzuri-client-ts/blob/main/docs/server.md) tells how,
  with an example to start from

Tsuzuri does not compute geometry, does not draw, and does not say what the numbers of a point mean.
What a credential means, and where versions, comments and permissions are kept, is yours to decide
([section 1.1](spec/protocol.md#11-what-this-document-does-not-define)).

## Where it stands

Tsuzuri works with two other parts, and each can be used without Tsuzuri.

- [Tabane](https://github.com/sakuzu/tabane) is a format of rows written as blocks of columns. The
  values of the fields of Tsuzuri are its values, and the blocks a document attaches are its files.
  An implementation of Tsuzuri needs it
- [Kasane](https://github.com/sakuzu/kasane) holds rows as tables of columns in memory. A program
  that shows many records may copy the state of a replica into it. Tsuzuri does not need it

## Documents

- [tsuzuri-client-ts](https://github.com/sakuzu/tsuzuri-client-ts#readme): how to install and use
  the client. Start here to use Tsuzuri in a program
- [GUIDE.md](GUIDE.md): the protocol explained, following one building from the first message to an
  undo, and the ideas behind it
- [spec/protocol.md](spec/protocol.md): the specification, for those who write a client or a
  sequencer
- [spec/schema.md](spec/schema.md): the specification of the schema
- [vectors/](vectors/README.md): the test vectors every implementation of the rules passes
- [CHANGELOG.md](CHANGELOG.md): the versions
- [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md): how to report a problem

To write a sequencer, read [section 11](spec/protocol.md#11-connection) for the messages,
[section 13.2](spec/protocol.md#132-blocks) for the store of blocks, and
[section 19](spec/protocol.md#19-requirements-and-capabilities) for what it must do. The command
`tsuzuri-check-sequencer` of tsuzuri-client-ts checks the messages of a sequencer that runs
([Test it](https://github.com/sakuzu/tsuzuri-client-ts/blob/main/docs/server.md#test-it)).

## Versions

The protocol, the schema and the vectors have one version, in the title of
[spec/protocol.md](spec/protocol.md), and each version is tagged `vX.Y.Z`. Within a major version,
the same batches give the same document. [Section 20](spec/protocol.md#20-versions-of-the-protocol)
gives the rule. The implementations have versions of their own.

## License

Copyright 2026 SAKAIDA Atsushi. Licensed under the Apache License 2.0 ([LICENSE](LICENSE)).
