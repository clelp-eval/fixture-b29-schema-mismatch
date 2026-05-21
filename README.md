# fixture-b29-schema-mismatch

The `echo` tool declares an `outputSchema` requiring an
integer `count`. The handler returns `structuredContent` whose
`count` is a string, contradicting the declared schema.

## Install
```
npm install && npm run build
```
