### General workflow

The starting point for these workflows is a correctly formatted markdown document (blog post or static page) with correctly formatted [YAML header](yaml-headers).

#### Blog posts

1. ensure the markdown file is correctly named. It **must** follow the format `yyyy-mm-dd-short-but-useful-title.md` for the website to build correctly. e.g. `2022-10-21-article-name.md`. Note if the date is in the future the article will not be visible after the website rebuild.
2. click `Add file` button and `Upload files`
3. select your article markdown and upload it

#### Static pages

Pages like [[/about/](https://seen-network.uk/about/)](https://seen-network.uk/about/) are not blog posts but static pages (they will not appear in our RSS feed). These are intended for pages that might develop over time, whereas ethical practice for blog posts is to only edit exceptionally and to add editorial notes where where you do.

1. create the page file using one of the following options:
    1. create a new file in the repository's root directory with a name to reflect the webpage's URL e.g. `guidance.md` will be available at `https://seen-network.u/guidance/`. This is the prefered method.
    2. create a new folder in the repository's root directory with a name to reflect the webpage's URL (e.g. `/guidance/`) and within it create a file called `index.md`. You could do this if you wish to add e.g. images that are specific to the page and unlikely to be used in other pages.
2. paste the finalised markdown-formatted content for the page and commit it to the codebase. The site will rebuild itself.
