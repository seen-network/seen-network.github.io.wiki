The YAML header is a just a few lines at the top of the document (post or page) that contain the metadata necessary for site to built correctly.  Minimal headers for posts and pages are:

#### Minimum yaml for a post

```
---
layout: post
title: "A post about something"
date: 2022-10-16
logo: 'assets/images/seen-logo-light.png'
subclass: post
author: seen
---
```

#### Minimum yaml for a page

```
---
layout: page
title: 'A page about something'
navigation: True
logo: 'assets/images/seen-logo-light.png'
---
```

### Additional 

**tags**

Adding tags helps users to filter posts to particular themes, subjects, or entities (people, organisations, etc). Notes:
- single tags don't need quoting (e.g. `tags: justice`)
- multiple tags should be quoted (e.g. `tags: 'justice crime'`)
- multiple-word tags should replace spaces with hyphens (e.g. `tags: 'justice capital-punishment'`)
- tagged posts are listed eg. https://seen-network.uk/tag/capital-punishment/

**cover**

This sets the header background image - e.g. `cover: 'assets/images/niceimage.jpg'`

**logo**

We currently have two logos - a light and a dark version. If the background image is dark use the dark version and vice versa. E.g.
- `logo: 'assets/images/seen-logo-light.png'`
- `logo: 'assets/images/seen-logo-dark.png'`
