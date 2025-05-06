> ⚠️ **DEPRECATED**: This “Dual-Stream Commit Sync & Auto Reset” system was replaced by the newer **[[GitHub-Driven Data Sync]]**.

The Version Control & Automatic Update feature was updated to depend on commits from the data file, rather than all commits.

The purpose of this patch was to eliminate over-triggering on unrelated commits, refactoring from a simple `any push → reset` system into a two-pronged approach that allows general code fixes or features to be pushed without triggering a data reset on any clients.

In practice, if the client missed the data-file build and the very next build was a code-only commit, this logic never fired, causing the client to remain permanently out-of-sync.

# First, a small change to the API

Support has been added for a `path` query parameter in the `getCommits` API endpoint:
```diff
--- a/pages/api/getCommits.js
+++ b/pages/api/getCommits.js
@@ -7,4 +7,4 @@
-    const { per_page = 5, page = 1, branch = "main" } = req.query;
+    const { per_page = 5, page = 1, branch = "main", path } = req.query;

     const owner = 'macglencoe';
     const repo = 'EmporiumWebsite';

@@ -16,1 +16,1 @@
-    const githubApiUrl = `https://api.github.com/repos/${owner}/${repo}/commits?per_page=${per_page}&page=${page}&sha=${branch}`;
+    const githubApiUrl = `https://api.github.com/repos/${owner}/${repo}/commits?per_page=${per_page}&page=${page}&sha=${branch}`+(path ? `&path=${path}` : '');
```

This allows the frontend the ability to request commits affecting a particular file, instead of all commits. In this case, we will be using it for the data file.

> ⚠️ In the new design we still use `path`, but we now also fetch the JSON at that SHA directly from GitHub instead of waiting for a build.

# `DataUpdate` component enhancements

This component is now responsible for fetching commits, getting the local commit, and the logic of comparing them and triggering a data reset if the conditions are met.

Three states are now tracked in this component:
- `dataCommits`: tracks the recent commits to the data file
- `recentDataCommitSha`: the SHA of the most recent data commit
- `localCommitSha`: the SHA stored in `localStorage`

```js
// LEGACY: used before GitHub-Driven Data Sync
// only commits touching cigar data file
const [dataCommits, setDataCommits] = useState([]);
const [recentDataCommitSha, setRecentDataCommitSha] = useState('');
// local commit
const [localCommitSha, setLocalCommitSha] = useState('');
```

These values states are obtained on mount, by fetching them in a `useEffect` with an empty dependency array

```js
// LEGACY: used before GitHub-Driven Data Sync
useEffect(() => {
    // fetch **only** commits touching cigar data file
    fetch(`/api/getCommits?path=${encodeURIComponent('public/data/consolidated_cigars.json')}
    &branch=cms&per_page=1`)
    .then(r => { return r.json(); })
    .then(data => { setDataCommits(data); });

    // fetch local commit sha
    if (!localStorage.getItem('tempData_sha')) return;
    setLocalCommitSha(localStorage.getItem('tempData_sha'));
}, []);
```

Another `useEffect` triggers when the `dataCommits` array is changed, obtaining the SHA of that commit

```js
// LEGACY: used before GitHub-Driven Data Sync
useEffect(() => {
    if (!dataCommits.length || dataCommits.length == 0) {
        console.error("No data commits found.");
        return;
    };
    setRecentDataCommitSha(dataCommits[0].sha);
}, [dataCommits]);
```

Finally, the logic of comparing our SHAs and isolating the conditions for a data reset is triggered in another `useEffect` when the SHA of either the server's commit or the most recent data commit changes.

The logic follows as such: If the local commit isn't up to date with the most recent data commit, and the server commit is the most recent data commit, trigger a data reset

```js
// LEGACY: used before GitHub-Driven Data Sync
useEffect(() => {
    if (!serverCommitSha || !recentDataCommitSha) return;
    
    if (localCommitSha === recentDataCommitSha) return;

    if (serverCommitSha === recentDataCommitSha) handleUpdate();

}, [serverCommitSha, recentDataCommitSha]);
```
> This SHA-equality + build-match logic still couldn’t catch “missed data then code” scenarios, and could race against a build in progress, leading to stale data.


# Submit page commit table

The commit table on `/submit` has been upgraded to show two streams:
1. **Data Commits vs. All Commits**: Shows whether the current (or upcoming) commit is a data commit, or ahead of the last data commit
2. **Data Commits vs. Local Commit**: shows four possible states:
   - **Case 1**: Local up-to-date with data commit → "="
   - **Case 2**: Out-of-sync and build in progress: → loading spinner
   - **Case 3**: Local ahead of data commit → "<"
   - **Case 4**: Server ahead of local → page refresh icon

# Comparison logic removed from `resetData.js`

Now, `resetData.js` will always trigger a data reset regardless of the conditions. The logic for comparisons has been moved to the `DataUpdate` component.

```diff
# LEGACY: used before GitHub-Driven Data Sync
--- a/utils/resetData.js
+++ b/utils/resetData.js
@@ -7,4 +7,2 @@

-    const localSha = localStorage.getItem('tempData_sha');
-    if (commitSha == localSha && !force) return;
```