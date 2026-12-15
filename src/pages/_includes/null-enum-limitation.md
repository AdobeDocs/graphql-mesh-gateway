API Mesh does not support `null` as an enum value in OpenAPI 3.0, OpenAPI 3.1, or JSON Schema sources. A source that contains a `null` value causes the following error:

```text
TypeError: Cannot read properties of null (reading 'toString')
```

For example, the following property causes the build to fail:

```json
"contentType": {
  "type": "string",
  "enum": ["image/png", "image/jpeg", null]
}
```

To allow the field to return `null`, remove `null` from the `enum` array and add `"nullable": true` to the field:

```json
"contentType": {
  "type": "string",
  "enum": ["image/png", "image/jpeg"],
  "nullable": true
}
```

<InlineAlert variant="warning" slots="text"/>

Do not define nullable enums using `anyOf` with a `{ "type": "null" }` option. API Mesh cannot build schemas that use this pattern.
