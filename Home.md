# King Street Emporium Website & Content Management System Documentation

This wiki documents the architecture, functionality, and logic of the King Street Emporium Website and Content Management System (CMS). It is intended for development and maintenance reference.

# Project Overview

The King Street Emporium Website and CMS manage an online catalog for cigars, pipes, tobacco, coffee, and tea. The website displays detailed product data through a directory-based structure. The CMS allows administrators to edit, add, and remove content without modifying the codebase.

Content is stored as structured JSON in a GitHub repository. The site is built using static generation with Next.js and deployed through Vercel. The CMS commits changes via the GitHub API and handles image uploads, data validation, error checking, and local change previews.

# Getting Started with Local Development

1. [Install Git](https://github.com/git-guides/install-git)

2. [Install Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

3. Clone this repository
   1. Navigate to the target directory (something like `User/Documents/GitHub/EmporiumWebsite`)
   2. Open a command prompt and [clone the repo](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository):
      ```bash
      git clone https://github.com/macglencoe/EmporiumWebsite.git
      ```
4. Install dependencies with `npm`
   ```
   npm install
   ```
5. Start the local development server
   ```
   npm run dev
   ```

# Architecture Overview

The entire website is built with **[Next.js](https://nextjs.org)**, using static site generation for fast load times, routing, and SEO optimization. It is deployed on [Vercel](https://vercel.com/home) from this GitHub repository. All product data in the site is stored in structured JSON files in the repository, allowing static pages to be generated on build. 

The Content Management System (CMS) is a clone of the public-facing website ([kingstreetemporium.com](https://kingstreetemporium.com)), with content management features added, deployed to a subdomain ([admin.kingstreetemporium.com](http://admin.kingstreetemporium.com)). This CMS allows administrators to edit data through a user-friendly interface without manual JSON editing. All changes made through the CMS are committed directly to GitHub using the GitHub API, maintaining a full version history of content updates.

The CMS keeps track of changes by storing them locally. A SHA-based system checks if the local data matches the server version. If the server data is more recent, the local data is updated automatically. See [[Version-Control-&-Automatic-Updating]]

Product Images are uploaded through the CMS to **[Vercel Blob Storage](https://vercel.com/docs/vercel-blob)**, with automatic compression to conserve space. See [[Images]]

# CMS Key Features

## JSON-Based Content Editing

The CMS dynamically generates input forms based on a JSON Schema, allowing direct interaction with structured data without manual file editing.

## Image Upload & Compression

The CMS integrates with Vercel Blob Storage to enable drag-and-drop uploads. Images are compressed in-browser before upload to reduce storage usage.

## Validation

Input validation is performed on critical fields, including slugs, to prevent data issues that could impact site stability.

## Data Sync

A SHA-based system automatically detects and updates local data when new data is available on the server.

## Barcode Lookup

A specialized page allows barcode scanning at the counter to retrieve prices. It also lists cigars without barcodes, organized by brand. 
