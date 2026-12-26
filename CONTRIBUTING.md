# Contributing

This repository holds the specification and the test vectors of Tsuzuri.

## Reporting a problem

Open an issue at <https://github.com/sakuzu/tsuzuri/issues>, in English or Japanese.

- For a mistake or an unclear point of the specification, name the section
- For a vector that seems wrong, name the file and the case, and say what your implementation gives
- A problem of the client in TypeScript belongs to
  [tsuzuri-client-ts](https://github.com/sakuzu/tsuzuri-client-ts/issues)

Do not open an issue for a security problem: see [SECURITY.md](SECURITY.md).

## Proposing a change

Open an issue first, so that the change can be agreed on before you write it. A pull request that
fixes a typing mistake needs none.

Check the documents with Node 24 or later:

```sh
npm install
npm run lint
```

The scenarios of `vectors/rules/` are written in the tests of tsuzuri-client-ts, which compare what
they give with the files here, so a change to those files starts there. A change to the answers of
the vectors waits for a major version ([section 20](spec/protocol.md#20-versions-of-the-protocol)).

Contributions are taken under the license of the repository, the Apache License 2.0
([LICENSE](LICENSE), section 5).
