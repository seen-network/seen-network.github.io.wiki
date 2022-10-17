The `seen` author should be used for all pages. Posts from individual members might be assigned to a generic user `network-member` or alternatively be assigned their own individual authors.

To add a new author you need to edit this file - https://github.com/seen-network/seen-network.github.io/blob/main/_data/authors.yml - open in browser and click the pen icon.

Format a new entry as follows and add it to the file.

```
big-wave-terfer:
  username: big-wave-terfer
  name: Big-Wave Terfer
  location: Terf Island
  url_full: https://personal.website/probably-a-very-bad-idea-to-add/
  bio: I got more brass than most of 'em, terfed with the best of 'em, etc..
  assets: assets/images/terf.png
```

(Don't forget to add the image file too - see [Embedding images](Embedding-images))

Posts by the author should have the following in the YAML:

```
author: robin
categories: big-wave-terfer
```

**Important:** the new author will not be properly activated unless they are linked to at least 1 post that contains the YAML header as above.
