# Firebase Hosting preview

The Firebase site is generated in this folder's `public` directory from the existing localhost mirror. The original `serve.py` and source files are not changed. The build copies the mirrored assets, rewrites Framer CDN URLs to local asset paths, and generates route-specific HTML variants for the routes handled by `serve.py`.

Run the build script before deploying. Firebase Hosting serves the generated static output while the original Python localhost server remains separate and unchanged.

## Deploy a temporary Firebase preview

From the repository root, run:

```powershell
py firebase-preview/build_static.py
firebase hosting:channel:deploy test-preview
```

Open the Channel URL printed by Firebase. Run both commands again after changing source HTML or mirrored assets. Do not run `firebase deploy` unless you intend to update the live Hosting channel.

For a local Firebase Hosting preview, run `firebase emulators:start --only hosting` from the repository root and open `http://127.0.0.1:5000`.

Firebase preview URLs are public to anyone with the link and expire after the channel's configured lifetime. This static copy includes large media files, so uploading it and loading videos can take time.

## Upload to Hostinger Web Hosting

1. Run `py firebase-preview/build_static.py` from the repository root.
2. In Hostinger hPanel, add or open a Custom PHP/HTML website and open its `public_html` directory in File Manager.
3. Upload the **contents** of `firebase-preview/public` into `public_html`, including hidden file `.htaccess`. Keep `index.html` directly in `public_html`, not in a nested `public` folder.
4. Wait for the upload to finish, then open the domain or temporary preview address Hostinger provides. Check the homepage and routes such as `/showcase` and `/contact`.
5. After changing the source HTML or assets, rebuild locally and upload the changed/new contents to `public_html` again.

This build is static, so it can use Hostinger Web Hosting and does not require the Python localhost server to run on the host. The localhost copy still runs separately with `py serve.py`.
