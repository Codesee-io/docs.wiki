When adding links between pages in the documentation, use the relative path, keeping in mind that when built, all files are turned into `file-name/index.html`.

This means, given the following structure:

`dir1/doc1.md`  
`dir2/doc2.md`

The built site structure will be:

`dir1/doc1/index.html`  
`dir2/doc2/index.html`

So, say you want to link from doc1 to doc2. Your link needs to be:

`[doc2](../doc2)`