> This API was refactored on May 7th, 2025: [[Legacy API Refactor]]

---

# Table of Contents
- [Commit (Create/Update) File to GitHub](#commit-createupdate-file-to-github)  
- [Get File Content from GitHub](#get-file-content-from-github)  
- [List GitHub Commits](#list-github-commits)  
- [Upload Image to Vercel Blob Storage](#upload-image-to-vercel-blob-storage)  
- [Delete Image from Vercel Blob Storage](#delete-image-from-vercel-blob-storage)  

---

---

## Commit (Create/Update) File to GitHub

> **Endpoint:**  
> `PUT /api/files/<path>`  
>  
> *e.g.*  
> `PUT /api/files/public/data/consolidated_cigars.json`

- Idempotent upsert: if the file exists on the target branch, its `sha` is fetched and included to update; otherwise it’s created.  
- Request body fields are:  
  - `content` (string): Base64‐encoded file contents  
  - `message` (string): Commit message  
  - `branch` (string, default `"main"`): Target branch

### Authentication  
Must have `GITHUB_TOKEN` set in your environment.  

### Request

```http
PUT /api/files/public/data/consolidated_cigars.json
Content-Type: application/json

{
  "content": "eyJmb28iOiJiYXIifQo=", 
  "message": "Update cigars data",
  "branch": "main"
}
```

### Success Response  

- **Status:** `200 OK`  
- **Body:**
  ```json
  {
    "message": "Committed successfully",
    "result": {
      /* GitHub’s response object for the commit/update */
    }
  }
  ```

### Error Responses

| Status | When                                             | Body                                               |
|--------|--------------------------------------------------|----------------------------------------------------|
| 400    | Missing/invalid `content` or `message`           | `{ "message": "content (string) and message are required" }` |
| 405    | Wrong HTTP method                                | `{ "message": "Method XYZ Not Allowed" }`          |
| 4xx    | GitHub API rejects (e.g. bad branch/ref, auth)   | `{ "error": { …GitHub error payload… } }`          |
| 500    | Internal/server error                            | `{ "message": "Error committing file: <reason>" }` |

---

## Get File Content from GitHub

> **Endpoint:**  
> `GET /api/files/<path>?sha=<commitSha>`  
>  
> *e.g.*  
> `GET /api/files/public/data/consolidated_cigars.json?sha=abc123`

- Proxies the raw contents of the file at the specified commit (or branch HEAD if no `sha`).  
- Automatically parses JSON; returns raw text for non-JSON content.

### Authentication  
Must have `GITHUB_TOKEN` set in your environment.

### Request

```http
GET /api/files/public/data/consolidated_cigars.json?sha=abc123
```

### Success Response  

- **Status:** `200 OK`  
- **Body:**  
  - JSON files → parsed JSON  
  - Other files → raw text  

### Error Responses

| Status | When                                    | Body                                  |
|--------|-----------------------------------------|---------------------------------------|
| 400    | Missing file path                       | `{ "message": "Missing file path" }`  |
| 405    | Wrong HTTP method                       | `{ "message": "Method XYZ Not Allowed" }`  |
| 4xx    | GitHub API error (e.g. file not found)  | `{ "message": "<GH error text>" }`    |
| 500    | Internal/server error                   | `{ "message": "<error details>" }`    |

---

## List GitHub Commits

> **Endpoint:**  
> `GET /api/commits?branch=<branch>&per_page=<n>&page=<i>&path=<file path>`  

- Returns the raw commit objects from GitHub for the given branch.
- `path` may be optionally specified to filter commits by affected file

### Authentication  
Must have `GITHUB_TOKEN` set in your environment.

### Request

```http
GET /api/commits?branch=main&per_page=10&page=2
```

### Query Parameters

| Parameter | Type   | Default | Description                           |
|-----------|--------|---------|---------------------------------------|
| branch    | string | `main`  | Branch name                           |
| per_page  | number | `5`     | Commits per page                      |
| page      | number | `1`     | Page index (1-based)                  |
| path      | string | null    | Path of file to filter commits by     |

### Success Response  

- **Status:** `200 OK`  
- **Body:**  
  ```json
  [
    {
      "sha": "abc123...",
      "commit": { /* commit details */ },
      /* …other GitHub API fields… */
    },
    /* …more commits… */
  ]
  ```

### Error Responses

| Status | When                                   | Body                              |
|--------|----------------------------------------|-----------------------------------|
| 405    | Wrong HTTP method                      | `{ "message": "Method XYZ Not Allowed" }`  |
| 500    | Missing token or internal error        | `{ "message": "Github token not found." }` |
| 4xx/5xx| GitHub API errors                      | `{ "error": { …GitHub error… } }` |

---

## Upload Image to Vercel Blob Storage

> **Endpoint:**  
> `POST /api/images`  

- Accepts a single file under form-field `file`.  
- Stores it at `images/<timestamp>-<originalName>` in Vercel Blob Storage.  
- Returns a public URL.

### Authentication  
Must have `BLOB_READ_WRITE_TOKEN` set in your environment.

### Request

```js
const form = new FormData();
form.append('file', myFile);

fetch('/api/images', {
  method: 'POST',
  body: form,
});
```

### Success Response  

- **Status:** `201 Created`  
- **Body:**  
  ```json
  { "url": "https://<blob-domain>/images/1591234567890-my-image.jpg" }
  ```

### Error Responses

| Status | When                                 | Body                                        |
|--------|--------------------------------------|---------------------------------------------|
| 400    | No `file` in form                    | `{ "message": "No file provided under “file” key." }` |
| 422    | Multipart parsing failed             | `{ "message": "File upload error: <reason>" }`       |
| 405    | Wrong HTTP method                    | `{ "message": "Method XYZ Not Allowed" }`            |
| 500    | Read/upload error                    | `{ "message": "Upload failed: <error>" }`            |

---

## Delete Image from Vercel Blob Storage

> **Endpoint:**  
> `DELETE /api/images?url=<blobUrl>`  

- Deletes the blob at the exact URL provided.

### Authentication  
Must have `BLOB_READ_WRITE_TOKEN` set in your environment.

### Request

```http
DELETE /api/images?url=https%3A%2F%2F<blob-domain>%2Fimages%2F1591234567890-my-image.jpg
```

### Success Response  

- **Status:** `200 OK`  
- **Body:**  
  ```json
  { "message": "Image deleted successfully" }
  ```

### Error Responses

| Status | When                                | Body                                      |
|--------|-------------------------------------|-------------------------------------------|
| 400    | Missing `url` param                 | `{ "message": "Missing ?url=<blob-url> to delete." }` |
| 405    | Wrong HTTP method                   | `{ "message": "Method XYZ Not Allowed" }`|
| 500    | Deletion error                      | `{ "message": "Error deleting image: <reason>" }` |
