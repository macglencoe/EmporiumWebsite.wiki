The API endpoints have been refactored to adopt a more [RESTful](https://aws.amazon.com/what-is/restful-api/), self-documenting, and resource-oriented structure. Previously separate "action" endpoints have been consolidated into clearly defined resource endpoints, distinguished by standard HTTP methods.

This seemingly minor update improves the maintainability of the API, making it easier to expand, while also aligning it with REST conventions.

The full API reference documentation can be found here: [[API Reference | API]]

![Flow Chart](https://github.com/macglencoe/diagrams/blob/main/API_Refactor.jpg?raw=true)

# Changes

## Files Resource
- Previous:
  - `POST /api/commit`: Commit file to GitHub
  - No direct endpoint to fetch file content
- New:
  - `PUT /api/files/<path>`: Create or update a file in GitHub repository
  - `GET /api/files/<path>` `?sha=<commitSha>`: Fetch file content from a specific commit, or HEAD if no SHA provided

## Commits Resource
- Previous:
  - `GET /api/getCommits` `?branch=<branch>&per_page=<n>&page=<i>&path=<file path>`: Retrieve paginated list of commits from GitHub 
    - Allows file path and branch to be specified
- New:
  - `Get /api/commits` `?branch=<branch>&per_page=<n>&page=<i>&path=<file path>`: No changes except for endpoint name

## Images Resource
- Previous:
  - `POST /api/uploadImage`: Upload an image to Vercel Blob Storage
  - `DELETE /api/deleteImage`: Delete an image by URL in body
- New:
  - `POST /api/images`: Upload an image to Vercel Blob Storage
  - `DELETE /api/images` `?url=<blobURL>`: Delete an image by URL in query

# Key Improvements
- **RESTful semantics**: Instead of `POST`, `PUT` is more accurate for idempotent upserts like committing files
- **Simplified routing**: Implements Next.js catch-all routing (`[...path]`) to dynamically handle nested file paths without query strings.

  For example:

  `PUT /api/files/public/data/cigars.json`
  
  

