# Overview
The GitHub-Driven Data Sync feature replaces the previously used static JSON data (baked into the build at deploy time) with dynamic runtime fetching directly from GitHub. This ensures the Content Management System (CMS) always uses the latest cigar data without waiting for a full rebuild.

# Motivation
This feature is an adaption from the goal described in [[Dual-Stream Commit Sync & Auto Reset | Dual‐Stream Commit Sync & Auto Reset: May 3, 2025]]. However, that feature was doomed due to the impossible nature of isolating the exact conditions for triggering data updates and locking commits based solely on local, server, and recent data SHAs. 

Previously, static data from build-time served as the primary "source of truth" for diffs, reverts, and data initialization. However, this approach made updates on the CMS cumbersome, requiring frequent rebuilds and complicated SHA comparison logic. The GitHub-Driven Data Sync resolves this by fetching and caching live data directly from GitHub commits on each update.

# Data Sources
## 1. Static Data
- Provided at build time
- Currently only used for routing (since Next.js requires static data for paths) and as initial state values for React `useState` hooks.

## 2. Canonical Data (`originData_*`)
- Stored in `localStorage`
- Fetched during runtime directly from GitHub
- Serves as the canonical reference point for all diffs, comparisons, and reverts.

## 3. Temporary Data (`tempData_*`)
- User-modified working copy of data fetched from GitHub
- Stored in `localStorage`

# Sync Logic
Implemented in `dataUpdate.js`:
```js
useEffect(() => {
  if (!serverCommitSha || !recentDataCommitSha) return;
  if (localCommitSha === recentDataCommitSha) return;

  handleUpdate();
}, [serverCommitSha, recentDataCommitSha]);
```

This logic ensures a reset is triggered when the locally stored SHA doesn't match the most recent GitHub commit that updated the data file.

# Diffing and Reverting
All diffs and reverts now compare the user's working data (`tempData_cigars`) to the local canonical data (`originData_cigars`), rather than the previous static build-time data.

This means the user can send a commit to GitHub, refresh data, and immediately begin working on a new update with all features included, instead of waiting 1-2 minutes for deployment.

# Routing and Initialization
- Next.js routing still depends on static build-time data (`props.data`) to ensure paths are correctly generated.

  This means that cigars added in a commit that hasn't finished deploying will not have a product page, and in the catalog will link to the `editNew` page. Changes can still be made, reverted, and submitted this way.

- React states are initially seeded from static data to prevent hydration errors, and then updated with live data once it's fetched and accessed from `localStorage`.

# API Modifications

Just like in [[Dual-Stream Commit Sync & Auto Reset | Dual‐Stream Commit Sync & Auto Reset: May 3, 2025#first-a-small-change-to-the-api]], the API endpoint `getCommits` supports filtering commits by file path (via `path` query parameter), allowing precise identification of the latest data-file commit.

