# King Street Emporium Website & Content Management System Documentation

The purpose of this wiki is to serve as a platform for documenting code and logic for future reference. 

# Project Overview

The King Street Emporium Website and Content Management System (CMS) are designed to provide a seamless, easy-to-manage online catalog for cigars, pipes, tobacco, coffee, and tea. The website showcases detailed product information through a directory-based structure, while the CMS allows administrators to efficiently update, add, and maintain content without direct code changes.

The CMS focuses on simplicity and reliability. Content is stored in structured JSON files, managed through a GitHub repository, and deployed via Vercel. The system gives administrators the ability to edit, add, and remove items, as well as upload images. The system also checks for errors in entry, compresses images, and displays change previews.

# Getting Started with Local Development

1. [Install Git](https://github.com/git-guides/install-git)

2. [Install Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

3. Clone this repository
   1. Navigate to the directory you wish to keep your local instance (something like `User/Documents/GitHub/EmporiumWebsite`)
   2. Open CMD and [clone the repo](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository):
      ```
      git clone https://github.com/macglencoe/EmporiumWebsite.git
      ```
4. From the same directory as before, install dependencies with `npm`
   ```
   npm install
   ```
5. You are now ready to start a local development server. From the same directory as before:
   ```
   npm run dev
   ```

# Architecture Overview

The entire website ([kingstreetemporium.com](https://kingstreetemporium.com)) is build with **[Next.js](https://nextjs.org)**, using static site generation for fast load times, routing, and SEO optimization. It is deployed on [Vercel](https://vercel.com/home) from this GitHub repository. All product data in the site is stored in structured JSON files in the repository, allowing static pages to be generated on build. 

The Content Management System (CMS) is a fork of the public-facing website, deployed to a subdomain ([admin.kingstreetemporium.com](http://admin.kingstreetemporium.com)), with content management features added. This CMS allows administrators to edit data through a user-friendly interface without manual JSON editing. All changes made through the CMS are committed directly to GitHub using the GitHub API, maintaining a full version history of content updates.

The CMS keeps track of changes by storing them locally. A SHA-based system checks if the local data matches the server version. If the server data is more recent, the local data is updated automatically. See [[Version-Control-&-Automatic-Updating]]

Product Images are uploaded through the CMS to **[Vercel Blob Storage](https://vercel.com/docs/vercel-blob)**, with automatic compression to conserve space. See [[Images]]

# CMS Key Features

## JSON-Based Content Editing

Unlike other Content Management Systems, this one is tailored to the needs of the online catalog. Instead of simply editing markdown files, a JSON Schema defines an input form, allowing a more visual, user-friendly way to directly interact with the structured JSON data.

## Image Upload & Compression

This CMS integrates with the blob storage API, allowing drag-and-drop uploads. Additionally, to conserve space on the blob, images are compressed right in the browser before uploading.

## Validation

A duplicate or missing slug can break the website. So, in each input form, validation is performed on necessary fields to prevent this.

## Data Sync

A SHA hash system compares local and server data versions, and updates local data automatically when new data is available on the server

## Barcode Lookup

This is a page provided to be used at the counter as a sort of non-transactional POS system. It allows for barcodes to be scanned, and the page displays the prices of the matching cigar(s). Additionally, a table is provided below which lists the prices of all cigars _without_ barcodes, grouped by brand. 
