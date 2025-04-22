# Table of Contents
- [Commit File to GitHub](#commit-file-to-github)
- [Get GitHub Commits](#get-github-commits)
- [Upload Image to Vercel Blob Storage](#upload-image-to-vercel-blob-storage)
- [Delete Image from Vercel Blob Storage](#delete-image-from-vercel-blob-storage)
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

# Get GitHub Commits
**Endpoint: `GET /api/getCommits`**

Retrieves a paginated list of commits from a specific branch in the configured GitHub repository

- The API directly proxies commit data from GitHub and does not alter the structure

## Authentication
- Requires the environment variable `GITHUB_TOKEN` to be set on the server
- The token must have access to the specified repository

## Request
**Method:**

`GET`

**Query Parameters**
Parameter | Type | Required | Default | Description
-- | -- | -- | -- | --
branch | string | No | main | The branch to fetch commits from
per_page | number | No | 5 | Number of commits to fetch per page
page | number | No | 1 | Pagination index (starts at 1)

**Example**

```bash
GET /api/getCommits?branch=main&per_page=10&page=2
```

## Success Response

**Status:**

`200 OK`

**Body**
An array of commit objects from the GitHub API (same format as: [Github Commits API](https://docs.github.com/en/rest/commits/commits?apiVersion=2022-11-28)
```json
[
  {
    "sha": "abc123...",
    "commit": {
      "message": "Your commit message",
      "author": {
        "name": "Author Name",
        "date": "2024-04-20T12:34:56Z"
      },
      ...
    },
    ...
  }
]
```

## Error Responses
Status Code | Description | Example Response
-- | -- | --
`405` | Method not allowed | `{ "message": "Only GET requests are allowed." }`
`500` | Missing token or internal error | `{ "message": "Github token not found." }`
`4xx/5xx` | GitHub API errors | `{ "error": { ...GitHub error response... } }`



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

`POST`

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

# Delete Image from Vercel Blob Storage
**Endpoint: `DELETE /api/deleteImage`**

This endpoint deletes an image stored in [Vercel Blob Storage](https://vercel.com/docs/vercel-blob), using the public URL of the file.

- The client must send the **exact blob URL** to delete
- No validation is performed on the URL structure as of now; errors will come directly from the blob service if the file doesn't exist.

## Authentication
Requires the environment variable `BLOB_READ_WRITE_TOKEN` to be set server-side.

## Request
**Method:**

`DELETE`

**Headers**
- `Content-Type: text/plain`

**Body:**
Plain text string of the public URL to delete

**Example:**
```
https://<your-vercel-blob-url>/images/my-image.jpg
```

## Success Response

**Status:**

`200 OK`

**Body:**
```json
{
  "message": "Image deleted successfully"
}
```

## Error Responses
Status Code | Description | Example Response
-- | -- | --
`405` | Method not allowed | `{ "message": "GET requests are not allowed." }`
`500` | Deletion failed | `{ "message": "Error deleting image: <reason>" }`
