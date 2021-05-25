MkDocs supports content reuse through the snippets extension.

Content reuse allows us to write (and edit) once, then use in multiple places. This helps when maintaining the docs.

## Create a snippet

Create a new file in the `snippets` directory (in the root of the repo)

Give it a meaningful name.

## Use a snippet

Wherever you want to insert the snippet's contents, add:

```
--8<-- "snippets/snippet-file-name.md"
```

At build, MkDocs inserts the snippet's contents.