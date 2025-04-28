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

The website is built with static pages, generated from product data on build. The product data is stored in a JSON file in the project repository.

The CMS makes a copy of product data in local storage, then changes are made to that local data. When changes are ready to be submitted, the local data is sent to the project repository as a commit. More on this in [Version Control & Automatic Updating](Version-Control-&-Automatic-Updating)

[!] An explanation of product data structure belongs here, but is yet to be written

# Key Features



