Once the editorial process is complete - SG or editors have agreed the text - you'll presumably have it in MS Word or a Google Docs document. For the website this needs to be converted into 'markdown' - which is a pure text document that encodes all the structure and formatting in the text.

### General workflow

A good way to do this is to use an online editor like https://markdownlivepreview.com/ or https://stackedit.io/app.

1. open up an editor in a web browser - it should open with an example document
2. if you're not familiar with markdown just look through the example to see how the structure and formatting is encoded. For example:
   - Word/GDoc title headings (H1 - H4) are represented by starting title lines with hash symbols (`#` - `####`)
   - emphasis is encoded with ** **bold** ** and _ _itallic_ _ (underlining isn't supported as by web convention it denotes links)
   - excerpts or quotations can be put into _blockquotes_ by prefixing the relevant lines with `>` e.g. `> bla bla..`
3. copy-paste the article text into the editor
4. work through the article text adding the appropriate markdown syntax until the preview looks like it should
5. when you're done, the markdown-encoded version on the left is what we need for the website so copy this to a text editor (eg. Notepad or similar) and save with a valid filename (see [Upload the article markdown file to Github](Upload-the-article-markdown-file-to-Github) page for guidance on how to name files as this is critical).

### Embedding images

Images require special handling:
1. navigate browser to the [`/assets/images/` folder](https://github.com/seen-network/seen-network.github.io/tree/main/assets/images)
2. click `Add file` button and `Upload files`
3. ensure your image file(s) have useful filenames. Good practice to prefix the filename with date e.g. `2022-10-21-filename.jpg` to help link it to its post.
4. drag and drop the image file from file manager or use the 'choose your files' dialogue box to upload
5. use the following syntax to embed the image in the document:

> `![accessible alt text for visually-impaired users](/image/2022-10-21-filename.jpg "mouse hover caption")`


