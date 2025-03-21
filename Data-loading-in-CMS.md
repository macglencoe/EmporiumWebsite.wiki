# Review
This feature varies from module to module, and it should be revisited and streamlined later on.
Original data is stored in the imported `consolidated_cigars.json` file. Throughout the entire site, it is used as a reference for comparisons and reversions.
The method for comparing and reverting typically follows this procedure:
1. Original data is obtained with `getStaticProps`
```javascript
export const getStaticProps = async ({ params }) => {
  const cigarsData = await import('../../../public/data/consolidated_cigars.json');
  const data = await cigarsData.default;
  const cigarIndex = data.findIndex((cigar) => cigar.slug === params.slug);
  const cigar = data[cigarIndex];

  return { data: { cigar, allCigars: data } };
}
``` 
2. A variable is created which represents the local data. However, since local data is not accessible until the page loads, it is initialized as a copy of the original
```javascript
const [cigarLocalData, setCigarLocalData] = useState(props.data);
``` 
3. Upon page load, local data is pulled from `localStorage`, and the aforementioned variable is replaced with this data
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
4. Now that the original data (`props.data`) and temporary local data (`cigarLocalData`) are stored in their own variables, they can be compared to identify changes, or reverted like so:
```javascript
onMetadataRevert={(e) => {
    setCigarLocalData({ ...cigarLocalData, [e.target.name]: props.data[e.target.name] })
}}
``` 
5. When it is time to save new data back to the local array, it is done like so:
```javascript
localStorage.setItem('tempData_cigars', JSON.stringify(cigarLocalData));
``` 