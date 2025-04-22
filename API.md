# Table of Contents
- [Commit File to GitHub](#commit-file-to-github)
- [Upload Image to Vercel Blob Storage](#upload-image-to-vercel-blob-storage)
# Commit File to GitHub
**Endpoint: `POST /api/commit`**

- If the file specified already exists, the current `sha` is fetched and included in the final request to perform an update.

- The content is base64-encoded automatically before being sent to GitHub

## Authentication:
Requires the environment variable `GITHUB_TOKEN` to be set server-side (not passed by the client).
## Request
**Method:**

`POST`

**Headers:**
- `Content-Type: application/json`

**Body (JSON):**
```json
{
  "filePath": "path/to/file/in/repo",
  "content": "${fileContent}",
  "message": "Updated example.json",
  "branch": "main"
}
```
## Success Response
**Status:**

`200 OK`

**Body:**
```json
{
  "message": "Committed successfully",
  "commitData": {
    "..."
  }
}
```

## Error Responses
Status Code | Description | Example Response
-- | -- | --
`405` | Method not allowed | `{ "message": "Only POST requests are allowed." }`
`400–499` | GitHub API error (e.g., bad ref, auth) | `{ "error": { ...GitHub error object... } }`
`500` | Internal server error | `{ "message": "Error committing file: <reason>" }`

# Upload Image to Vercel Blob Storage
**Endpoint: `POST /api/uploadImage`**

This endpoint allows uploading a single image file. The file is stored in [Vercel Blob Storage](https://vercel.com/docs/vercel-blob), and a public URL to the uploaded image is returned.

- Only one file is accepted per request
- The file is uploaded under the `images/` directory with its original file name, and a random suffix
- The file's MIME type is preserved if provided by the client

## Authentication
Requires the environment variable `BLOB_READ_WRITE_TOKEN` to be set server-side.

## Request
**Method:**

`Post`

**Headers:**
- N/A

**Body (Form Data):**
Key | Type | Required | Description
-- | -- | -- | --
file | File | ✅ | The image file to upload

  **Example:**
  ```js
  const formData = new FormData();
  formData.append('file', myFile);


  const response = await fetch('/api/uploadImage', {
      method: 'POST',
      body: formData,
  });
  ```

## Success Response
**Status:** `200 OK`

**Body:**
```json
{ "url": "https://<vercel-blob-url>/images/my-image.jpg" }
```
- `url`: Publicly accessible URL for the uploaded image in Vercel Blob Storage

## Error Responses
Status Code | Description | Example Response
-- | -- | --
`400` | No valid file provided | `{ "message": "No valid file uploaded." }`
`405` | Method not allowed | `{ "message": "GET requests are not allowed." }`
`422` | File parsing failed | `{ "message": "Failed to process file: <reason>" }`
`500` | Upload or read failed | `{ "message": "<error message>" }`
