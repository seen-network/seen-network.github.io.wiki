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
- single tag - `tags: justice`
- multiple tags - `tags: 'justice crime'`
- multiple-word tags (use hyphens) - `tags: 'justice capital-punishment'`
- tagged posts are listed eg. https://seen-network.uk/tag/capital-punishment/

**author**

To add a new author and assign posts to them see [Adding a new author](Adding-a-new-author).

**cover**

This sets the header background image - e.g. `cover: 'assets/images/niceimage.jpg'`. You'll need to add a new banner image to the [`/assets/images` folder](https://github.com/seen-network/seen-network.github.io/tree/main/assets/images).

**logo**

We currently have two logos - a light and a dark version. If the background image is dark use the dark version and vice versa. E.g.
- `logo: 'assets/images/seen-logo-light.png'`
- `logo: 'assets/images/seen-logo-dark.png'`
