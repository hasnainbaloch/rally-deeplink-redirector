# Deeplink Redirector

This is a simple redirector for testing deep links in emails.

## How to Deploy on GitHub Pages

1. Create a new repository (e.g., `rally-deeplink-redirector`).
2. Upload the `index.html` file from this ZIP.
3. Commit and push.
4. Go to **Settings → Pages** and enable GitHub Pages for the `main` branch.
5. Use the URL:

   ```
   https://<username>.github.io/rally-deeplink-redirector/?token=<TOKEN>&email=<EMAIL>&redirect=signup&clubId=3
   ```

This will automatically redirect to:
```
pongverse://verify-email?token=<TOKEN>&email=<EMAIL>&redirect=signup&clubId=3
```
