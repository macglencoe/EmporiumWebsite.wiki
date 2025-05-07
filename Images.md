Image handling and retrieval is a key feature of the Content Management System. This article outlines the steps taken to [[Images#Uploading an image|upload an image]], [delete an image](#deletion), and [retrieve it from the server](#retrieval)

Additionally, the all-important [fancy progress bar](#progress-bar) is briefly mentioned.
***


# Image Handling
[Flow Chart](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Images.drawio&dark=1#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fmacglencoe%2Fdiagrams%2Fmain%2FImages.drawio)
![Flow Chart](https://github.com/macglencoe/diagrams/blob/main/Images.jpg?raw=true)

## Uploading an image

The `ImageUpload` component provides a file input field and a corresponding handler to set the file:

```jsx
// imageUpload.js

export const ImageUpload = (props) => {
    const [selectedFile, setSelectedFile] = useState(null);
    // ...

    const handleFileChange = (event) => {
        setSelectedFile(event.target.files[0]);
    };
    // ...
    return (
        // ...
        <input type="file" onChange={handleFileChange} />
        // ...
    )
}
```

### Processing

Near the file input mentioned before, an 'Upload' button is available:

```jsx
// imageUpload.js

export const ImageUpload = (props) => {
    // ...
    return (
        // ...
        <button onClick={handleUpload}>Upload</button>
        // ...
    )
}
```

Before the image is uploaded to storage, though, it has to undergo some processing in the upload handler.

First, it must be compressed to a desirable file size. The max size for client uploads on Vercel is [4.5MB](https://vercel.com/docs/vercel-blob#server-and-client-uploads). However, to further cut down on storage usage, the target size for cigar images will be <u>1MB</u>, which is more than enough.

```jsx
// imageUpload.js
import browserImageCompression from "browser-image-compression";
// ...

const handleUpload = async () => {
    if (!selectedFile) return;

    let compressedImage

    try {
        compressedImage = await browserImageCompression(selectedFile, {
            maxSizeMB: 1,
            onProgress: onProgress,
            fileType: selectedFile.type
        })
    } catch (error) {
        // ...
    }
}
```
The compression is done with the [browser-image-compression](https://www.npmjs.com/package/browser-image-compression) node library. 

`browserImageCompression` `onProgress` event is set to `onProgress`, which is covered in [Progress Bar](#progress-bar)

```jsx
// imageUpload.js
const fileName == props.fileName ?? "image"
// ...

const fileExtension = selectedFile.type.split("/")[1];
const fixedFile = new File([compressedImage], `${fileName}.${fileExtension}`, {
    type: compressedImage.type
});
```
After the image is compressed, a new file is created, with the name specified in the `ImageUpload` tag attributes, or "image" if null

```jsx
// imageUpload.js
// ...
const formData = new FormData();
formData.append('file', fixedFile);
// ...
const response = await fetch('/api/uploadImage', {
    method: 'POST',
    body: formData,
});
```
Finally, the file is packaged into a form, then sent as the body of a `POST` request to `api/uploadImage`


#### Progress Bar

```jsx
// imageUpload.js
const [compressionProgress, setCompressionProgress] = useState(0);
// ...
const onProgress = (progress) => {
    console.log(`Compression progress: ${progress}%`);
    setCompressionProgress(progress);
}
```
The `onProgress` function includes a parameter `progress`, a number equal to or between 0 - 100, indicating the percentage of progress compressing.

This value is passed to a `useState` variable, `compressionProgress`.

The Progress Bar itself involves somewhat complicated math and manipulation via styling. Since the developer of this website is masochistic and has a penchant for needlessly complex, novel components, they have made a sort of _inverted_ progress bar. The whole width of the bar represents the whole size of the original file. As the compression progresses, the bar shrinks in value, until at 100% progress it reaches the point at which it would represent the portion of the original file size that the target size is (in this case, 1MB).

This point is marked, to give the user a visual representation of how much the file is being compressed. Additionally, during the compression progress, the file size at that point in compression is continuously calculated, based on the original size and the target (1MB). However, this is merely an estimate, and it has no real purpose other than aesthetic and novelty value.

Images may do the explanation more justice, however:

**A 3.05MB file at 19% compression progress:**

![image](https://github.com/user-attachments/assets/ff9033a7-7f1c-486a-8178-95145fe251eb)

**A 3.06MB file at 92% compression progress:**

![image](https://github.com/user-attachments/assets/7c8cc4c2-6fce-455c-bf69-e132b7e82338)

**An 11.82MB file at 50% compression progress:**

![image](https://github.com/user-attachments/assets/1b7ef09a-d5fb-4037-865b-7bf453f0f950)

**A 1.36MB file at 50% compression progress:**

![image](https://github.com/user-attachments/assets/c7733678-ce2d-48e6-a53b-e2b509f11805)


```jsx
{
    compressionProgress > 0 &&
    <div className="compression-progress">
        <div>

            <label htmlFor="compression">Compressing...</label>
            <p>
                {
                    selectedFile.size > 1048576
                        ? `${(selectedFile.size / 1048576).toFixed(2)}MB`
                        : `${(selectedFile.size / 1024).toFixed(2)}KB`
                }
            </p>
            <p>{compressionProgress}%</p>
        </div>
        <span style={{
            position: "absolute",
            bottom: "0",
            left: `${(
                (
                    selectedFile.size - (selectedFile.size - 1048576) * (100 / 100)
                ) / selectedFile.size
            ) * 100}%`

        }} className="target">1MB</span>
        <span style={{
            position: "absolute",
            bottom: "0",
            left: `${(
                (
                    selectedFile.size - (selectedFile.size - 1048576) * (compressionProgress / 100)
                ) / selectedFile.size
            ) * 100}%`
        }} className="current">{(selectedFile && Math.round(((selectedFile.size - (selectedFile.size - 1048576) * (compressionProgress / 100)) / 1048576) * 100) / 100)} MB</span>
        <progress value={Math.round(
            (
                (
                    selectedFile.size - (selectedFile.size - 1048576) * (compressionProgress / 100)
                ) / selectedFile.size
            ) * 100
        )} max="100" id="compression">{compressionProgress}%</progress>
    </div>
}
```

If `compressionProgress` is at or below 0, the progress bar is not shown.

### Replacement

```jsx
// imageUpload.js
// ...

if (props.onImageUpload) {
    props.onImageUpload();
}

const response = await fetch('/api/uploadImage', {
    method: 'POST',
    body: formData,
});

```

In `handleUpload`, before the request has been made to `api/uploadImage`, the `onImageUpload` prop event is called.

```jsx
// crudForm.js
// ...

const onImageUpload = () => {
    if (localData.image) {
        alert("Former image will now be deleted");
        handleDeleteImage(localData.image)
    }
    // ...
}
```

In the `CrudForm` component, this event checks if the local data already has an image URL, and if it does, it deletes it.

This ensures that new uploads effectively _replace_ their predecessor, instead of just changing the URL and bloating the server storage.

## Deletion

```jsx
// imageDelete.js

export const ImageDelete = (props) => {
    const handleDeleteImage = async () => {
        await props.handleDeleteImage(props.url);
    }
    return (
        <>
        <div>
            <button onClick={handleDeleteImage}>Delete Image</button>
            // ...
        </div>
        </>
    )
}
```

The `ImageDelete` component allows for manual deletion of the current image by the user. The handler points to the `handleDeleteImage` prop event, eliminating the need for redundant code.

```jsx
// crudForm.js

const handleDeleteImage = async (url) => {

    const response = await fetch('/api/deleteImage', {
        method: 'DELETE',
        body: url
    })

    const data = await response.json();

    if (response.ok) {
        console.log('Image Deleted Successfully');
        onImageDeleteSuccess();
    } else {
        console.error("Deletion failed: ", data.message)
    }
}
```

In `CrudForm`, `handleDeleteImage` sends a `DELETE` request to `api/deleteImage` with the url as the body. <u>Note that this is improper use of the body key in network requests, and should be changed later</u>

After the response is confirmed as ok, the `onImageDeleteSuccess` function is called

```jsx
// crudForm.js

const onImageDeleteSuccess = () => {
    const { image, ...rest } = localData;
    setLocalData(rest);}
```

`onImageDeleteSuccess` removes the `image` key from localData.

# Retrieval

Retrieving an image is a very simple process, as the web address for the URL is stored in each cigar's metadata.
```jsx
// [slug].js
// ...
<ProductImage
  src={cigar.image}
  fallbackSearch={encodeURIComponent(cigar['Cigar Brand'] + ' ' + cigar['Cigar Name'])}
/>
// ...
```
