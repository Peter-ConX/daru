# darklogs.org — Bug Bounty Scope

A single-page site for the darklogs.org bug bounty scope: in-scope assets, severity grading, the two assigned test tasks, the test account, the report address and the out-of-scope boundary.

## Files

- `index.html` — the whole site (styles and scripts are inline; no build step)
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Publish on GitHub Pages

1. Push these files to the root of the `Peter-ConX/daru` repository.
2. On GitHub open **Settings → Pages**.
3. Under **Build and deployment** choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. The site appears at `https://peter-conx.github.io/daru/` after a minute or two.

To use a custom domain later, add it under Settings → Pages → Custom domain and commit a `CNAME` file.

## Editing

- Severity classes live in the `#sevGrid` section of `index.html`; the filter chips count them.
- The test account is in the `#account` section.
- The report address appears in the hero, the task cards and the `#report` section.
