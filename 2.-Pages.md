Adding pages to your site is as easy as creating folders for each of them within the pages/ directory, and placing an index.pug file in each.

The "root" or "home" page of your site does not need to live in its own folder—it will just need an index.pug file at the root of pages/.

A site with a homepage, about page, and contact page might have a pages/ structure like this:

```
pages/
  |-- index.pug
  |-- about/
      |-- index.pug
  |-- contact/
      |-- index.pug
```