# SEEN website authoring guide

### Basic workflow

1. draft the article and follow the SG's editorial process to agree the text
1. [reformat the article in markdown](Formatting-in-markdown)
2. [add an appropriate YAML header](yaml-headers)
2. [upload the file to Github](Upload-the-article-markdown-file-to-Github)
3. [upload any embedded images to Github](../Formatting-in-markdown#embedding-images)

### Automated site rebuild

After both steps 2 and step 3 (if relevant) the site will automatically rebuild itself, which should take 2-3 minutes. Progress can be monitored [in the repository's Actions tab](https://github.com/seen-network/seen-network.github.io/actions). Two new items will appear, the second labelled "pages build and deployment". Once this has ticked green the build is complete.  If the build fails a red cross will appear. Seek help from network's IT lead or a web developer familiar with Github Pages and Github Actions.