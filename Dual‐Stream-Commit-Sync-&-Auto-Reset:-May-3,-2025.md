The Version Control & Automatic Update feature has been updated to depend on commits from the data file, rather than all commits.

The purpose of this patch is to eliminate over-triggering on unrelated commits, refactoring from a simple `any push → reset` system into a two-pronged approach that allows general code fixes or features to be pushed without triggering a data reset on any clients.

# First, a small change to the API

Support has been added for a `path` query parameter in the `getCommits` API endpoint:
```diff
@@ -6,6 +6,6 @@ export default async function handler(req, res) {

-    const { per_page = 5, page = 1, branch = "main" } = req.query;
+    const { per_page = 5, page = 1, branch = "main", path } = req.query;

     const owner = 'macglencoe';
     const repo = 'EmporiumWebsite';

-    const githubApiUrl = `https://api.github.com/repos/${owner}/${repo}/commits?per_page=${per_page}&page=${page}&sha=${branch}`;
+    const githubApiUrl = `https://api.github.com/repos/${owner}/${repo}/commits?per_page=${per_page}&page=${page}&sha=${branch}`+(path ? `&path=${path}` : '');
```

This allows the frontend the ability to request commits affecting a particular file, instead of all commits. In this case, we will be using it for the data file.

# `DataUpdate` component enhancements

This component is now responsible for fetching commits, getting the local commit, and the logic of comparing them and triggering a data reset if the conditions are met.

> This documentation is incomplete. It will be finished later