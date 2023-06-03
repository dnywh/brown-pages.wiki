## Stubs
Some physical areas warrant a publicly-live guide page despite not yet containing useful content. This is so members of the public can find these pages and (hopefully) contribute content. We call these pages ‘stubs’, like they do on Wikipedia.

Stubs are marked in guide page frontmatter like so:

```
stub: true
```

Remove the above `stub` frontmatter line when the page is no longer a stub.

## Hubs
Some pages serve only to contain and route to guides within them. An example is the [Queensland](https://brownpages.org/australia/queensland/) page which, as a large state, is too broad to give helpful information but can point towards its children. We call these pages ‘hubs‘.

Hubs are typically only ever accessed from breadcrumbs. They do not require any special frontmatter to mark them as hubs; this is determined programmatically by the following:

```njk
{% if childGuides.length %}
```

Yes, this technically means that hubs can show their own unique content (below the templated ”Hyperlocal information is available for specific parts of...”).

Remember to remove the following frontmatter to enable a previously-unpublished page as a hub:

```
permalink: false
```

Please also remember to _add_ the following frontmatter so its URL renders properly:

```
country: Country Name Here
```

## Drafts
We avoid committing and publishing draft guide content to the site, despite the above `stub` feature making it easy to do so (given the content won’t be published). Keep draft guide content in Notion until it is ready for the world

