# GraphQL code generation example

The accompanying config uses the client preset and SHA-256 persisted documents.
In development, pass the generated `persisted-documents.json` as the `documents`
option to `graphql({ url, persisted: false, documents })`; its hash-to-query map
supplies the query text. In production omit the manifest and use the default
persisted mode, which sends only the hash and variables.
