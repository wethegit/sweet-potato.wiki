## Set up
Use the sweet potato peeler to create a new project. In it's most basic form, you can set up and start working on a new project like so:

```
$> npx @wethegit/sweet-potato-peeler my-website
$> cd my-website
$> npm run start
```

This will give you all of the elements that you might need out of the box, but if you would prefer to start from a specific template, you can use one of the tree templates available at in the [bootstrap repo](https://github.com/wethegit/bootstrap/).

Current available templates are:
- default
- nintendo
- pokemon

```
$> npx @wethegit/sweet-potato-peeler my-website --demplate default
```

## Pages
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

## Localization
If you're creating localized versions of your pages (different languages), you can have all your data live in YAML files, which are accessible via the Pug templates.

This will allow you, for example, to have an English page and a French page; while still only using a single page template.

### Page-specific language data
To create language-specific data files, you must include a locales/ folder for each page at the same level as the page's Pug template (index.pug).

Within this locales/ folder, you must then create a default.yaml file for the default language.

Any other languages you need should be created as appropriately-named YAML files.
For example, the file that lives at pages/about/locales/fr.yaml would have a final URL path of fr/about/.

Here's a full example of file structure, with French and Spanish localizations for each page:

```
pages/
  |-- index.pug
  |-- locales/
      |-- default.yaml
      |-- fr.yaml
      |-- es.yaml
  |-- about/
      |-- index.pug
      |-- locales/
          |-- default.yaml
          |-- fr.yaml
          |-- es.yaml
  |-- contact/
      |-- index.pug
      |-- locales/
          |-- default.yaml
          |-- fr.yaml
          |-- es.yaml
```

#### Example
Let's say your pages/locales/default.yaml looked like this…

```yaml
# pages/locales/default.yaml

banner:
  title: This is the main heading
  body: This is some body copy that lives in the banner.
```

…and your pages/locales/fr.yaml looked like this:

```yaml
# pages/locales/fr.yaml

banner:
  title: Ceci est le titre principal
  body: Ceci est une copie du corps qui vit dans la bannière.
```

You could then access this data from within the pages/index.pug file, by doing:

```pug
//- pages/index.pug

header.main-header
  h1= page.banner.title
  p= page.banner.body
```

As you can see, all of the page's YAML data is available to the Pug template via the Pug variable: page.