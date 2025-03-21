# Review
Slug validation is the mainstay for preventing duplicate entries, loops, and a myriad of other front and back-end issues.
There are three modules in which slug validation takes place: `add.js`, `edit.js`, and `editnew.js`.
In all three, `isSlugUnique: (localData)` is a method which is passed to the `<CrudForm>` component. There are currently some experimental variations between the modules, though.
## `add.js` and `edit.js` slug validation
```javascript
const isSlugUnique = (localData) => {
    if (localData)
    {const slugExists = allCigarsLocalData.some((cigar) => cigar.slug !== localData.slug && cigar.slug === generateSlug(localData));
    return !slugExists;}
}
``` 
Here, the current cigar is checked against all other cigars in the local array, but only the `['slug']` field.
<ins>**This presents a vulnerability for duplicate creation!**</ins> Since it does not check the `['new-slug']` field, if two objects are changed to have new slugs that are different from their original slugs, but identical to each other, it will not be detected.
## `editnew.js` slug validation
```javascript
const isSlugUnique = (localData) => {
    if (localData) {
        const slugExists = allCigarData.some((cigar) => 
            (cigar.slug !== localData.slug && cigar.slug === generateSlug(localData)) || 
            (cigar['new-slug'] && cigar['new-slug'] === generateSlug(localData))
        );
        return !slugExists;
    }
}
```
As an experimental solution to the vulnerability presented in the previous item, the `editnew.js` module will check against `['new-slug']` as well as `['slug']`. 
## Slug Generation
The method for slug generation is identical across all three previously mentioned modules. It is an independent method, and in the future could be relegated to a util file. It uses the `localData` property's `['Cigar Brand']` and `['Cigar Name']` fields, and regular expressions to generate a slug.
```javascript
const generateSlug = (localData) => {
    if (localData) {
        const slug = (localData['Cigar Brand'] + ' ' + localData['Cigar Name']).toLowerCase().replace(/[^a-z0-9\s]/gi, '').replace(/\s+/g, '-');
        return slug;
    }
}
``` 