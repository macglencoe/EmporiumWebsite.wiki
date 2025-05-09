> ⚠️ DEPRECATED: This article needs to be rewritten to reflect the changes in [[GitHub Driven Data Sync]] as well as focus on the process and lifecycle of <u>temporary data<u/>

In the **Content Management System (CMS)** web-app, in order for changes to be made in batches, there must exist a mutable array which persists across pages. The best way to do this is storing a copy of the original data locally.

# 1. Initializing Local State
A state is initialized using the static props as a fallback until actual local data is loaded
```javascript
const [cigarLocalData, setCigarLocalData] = useState(props.data);
``` 

# 2. Overriding with temporary local data
After the page mounts, the temporary data is parsed and, depending on the module, the result is assigned to the state.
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

# 3. Comparing and Reverting Data
With both the original and local versions loaded, fields can be compared and reverted individually against the original data detailed in [[Github Driven Data Sync: Canonical Data|GitHub Driven Data Sync#2-canonical-data-origindata_]]
```javascript
onMetadataRevert={(e) => {
    setCigarLocalData({ ...cigarLocalData, [e.target.name]: cigarOriginData[e.target.name] })
}}
``` 

# 4. Saving Data
When ready, changes are saved back to `localStorage`
```javascript
localStorage.setItem('tempData_cigars', JSON.stringify(cigarLocalData));
``` 