> As of [e118610](https://github.com/macglencoe/EmporiumWebsite/commit/e1186100a232268d3271c190c07879b3f0cc3cc8) and until future updates, all data handling operations are only in the context of cigars.

This page and subsidiary pages concern how data is retrieved and processed within the website's code. 

# Retrieval
## Canonical data
### Public site (`main`)
In the `main` branch of the site, original data is stored in JSON arrays in `/public/data`. In order to retrieve this data, the `getStaticProps` method is used:
```javascript
export const getStaticProps = async ({ params }) => {
  const cigarsData = await import('../../../public/data/consolidated_cigars.json');
  const data = await cigarsData.default;
  const cigarIndex = data.findIndex((cigar) => cigar.slug === params.slug);
  const cigar = data[cigarIndex];

  return { data: { cigar, allCigars: data } };
}
```
### Admin web-app (`cms`)
In the Content Management System (CMS) web-app, canonical data is stored locally using the `localStorage` Web API. This enables canonical data to be instantly fetched from GitHub, instead of waiting for deployment to finish.

More on this: [[Github Driven Data Sync]]

## Temporary data
The **CMS (Content Management System)** relies on an array of current changes being saved locally, so that it is both mutable and persistent across pages. It is stored using the `localStorage` Web API.

More about this: [[Data loading in CMS]]

# Slugs
## What is a slug?

Although the name might remind you of a mollusc, the term **'slug'** in web publishing refers to a part of a URL which identifies a particular page. For example:

example.com/blog/<ins>best-coffee-shops-in-martinsburg</ins>

Here, <ins>best-coffee-shops-in-martinsburg</ins> is the *slug* of the URL. It's human-readable, derived from the contents of the page it represents, and most importantly, unique.

The term originates from newspaper publishing, where 'slugs' or 'slug-lines' were given to articles for internal use, allowing editors and staff to easily identify and manage them.

More about this: [Wikipedia - Clean URL: Slug](https://en.wikipedia.org/wiki/Clean_URL#Slug)

## Why use slugs?
Each cigar has its own slug, which is a concatenation of it's brand and name. For example, an *Oliva* cigar named *Serie G* would be identified by this slug: `oliva-serie-g`.

By identifying cigars this way, it ensures that there can exist no two cigars with the same name under the same brand. In other words, no duplicate cigars.

When using the CMS to create or edit a cigar, if the cigar's slug matches an existing one, it won't be allowed. 

More about this: Next section

## Generation and Validation
As mentioned in the previous section, a cigar's slug is a concatenation of it's brand and name. [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression) are used to ensure it uses the correct format.

First, the brand and name are concatenated with a space between:
```javascript
data['Cigar Brand'] + ' ' + data['Cigar Name']
```
Then, two `replace()` regex operations are carried out on the resulting string:
- ```javascript
  .replace(/[^a-z0-9\s]/gi, '')
  ```
  Effect: This removes all special characters and punctuation, keeping only letters, numbers, and spaces.
- ```javascript
  .replace(/\s+/g, '-')
  ```
  Effect: This replaces all spaces with hyphens (`-`)

Before an attempt is made to submit a new cigar, or changes to an existing cigar, the system checks if the generated slug is unique. If it is not unique, the attempt to submit is blocked.

More about this: [[Slug Validation & Generation]]