# Quick Math Trainer PWA

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `quick-math-trainer`.
2. Upload every file and folder from this package to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**
5. Click **Save**.
6. Open the GitHub Pages URL in Safari on your iPhone.
7. Tap **Share → Add to Home Screen → Add**.

The app supports offline use after the first successful visit.

## Important update note

When changing cached app files, change this line in `service-worker.js`:

```js
const CACHE_NAME = 'quick-math-v1';
```

For example, change `v1` to `v2`, then commit and push again.
