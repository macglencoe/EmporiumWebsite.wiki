> ⚠️ DEPRECATED: This article needs to be rewritten to reflect the changes in [[GitHub Driven Data Sync]] as well as focus on the process and lifecycle of <u>temporary data<u/>

In this system, original data is stored in the `consolidated_cigars.json` server file. This file serves as the source of truth for comparisons and reversion operations. Local data, saved in `localStorage`, enables temporary edits that do not overwrite the original until explicitly saved.

> ⚠️ Note: This process varies slightly between modules and should be reviewed and unified in future refactors.

# 1. Loading Original Data with `getStaticProps`
The original cigar data is loaded statically at build time. This enables pages to be pre-rendered with cigar details.
```javascript
export const getStaticProps = async ({ params }) => {
  const cigarsData = await import('../../../public/data/consolidated_cigars.json');
  const data = await cigarsData.default;
  const cigarIndex = data.findIndex((cigar) => cigar.slug === params.slug);
  const cigar = data[cigarIndex];

  return { data: { cigar, allCigars: data } };
}
``` 
# 2. Initializing Local State
A local state variable is initialized using the static props as a fallback until actual local data is loaded.
```javascript
const [cigarLocalData, setCigarLocalData] = useState(props.data);
``` 
# 3. Overriding with Temporary Local Data
After the page mounts, the system checks `localStorage` for temporary edits. If any are found, they replace the default local state.
```javascript
useEffect(() => {
  if (typeof window !== 'undefined') {
    pullTempData();
  }
}, []);
const pullTempData = () => {
  const tempData = JSON.parse(localStorage.getItem('tempData_cigars'));
  const firstCigarWithSameSlug = tempData.find((cigar) => cigar.slug === cigarLocalData.slug);
  setCigarLocalData(firstCigarWithSameSlug);
}
``` 
# 4. Comparing and Reverting Fields
With both the original and local versions loaded, fields can be compared and reverted individually.
```javascript
onMetadataRevert={(e) => {
    setCigarLocalData({ ...cigarLocalData, [e.target.name]: props.data[e.target.name] })
}}
``` 
# 5. Saving Changes to Local Storage
When ready, changes are saved back to `localStorage`
```javascript
localStorage.setItem('tempData_cigars', JSON.stringify(cigarLocalData));
``` 