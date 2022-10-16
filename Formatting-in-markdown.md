Once the editorial process is complete - SG or editors have agreed the text - you'll presumably have it in MS Word or a Google Docs document. For the website this needs to be converted into 'markdown' - which is a pure text document that encodes all the structure and formatting in the text.

### General workflow

A good way to do this is to use an online editor like https://markdownlivepreview.com/ or https://stackedit.io/app.

1. open up an editor in a web browser - it should open with an example document
2. if you're not familiar with markdown just look through the example to see how the structure and formatting is encoded. For example:
   - MSWord/GDoc title headings (H1 - H4) are represented by starting title lines with hash symbols (`#` - `####`)
   - emphasis like bold and itallic is encoded e.g. ** **bold** ** and _ _itallic_ _ (underlining isn't supported as by web convention it denotes links)
   - see examples for excerpts/block quotations, links, numbered/bulleted (ordered/unordered) lists, embedded images, etc.
3. copy-paste the article text into the editor
4. work through the article text adding the appropriate markdown syntax until the preview looks like it should
5. when you're done, the markdown-encoded version on the left is what we need for the website so copy this to a text editor (eg. Notepad or similar) and save with a valid filename (see [Upload the article markdown file to Github](Upload-the-article-markdown-file-to-Github) page for guidance on how to name files as this is critical).
6. next you need to [add a YAML header](yaml-headers)




