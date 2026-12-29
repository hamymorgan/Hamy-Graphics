# Instagram gallery setup for GitHub Pages

The gallery on this website reads `instagram-feed.json`. A GitHub Action refreshes that file every hour, so the website never exposes your private Instagram access token.

## 1. Publish this folder to GitHub Pages

1. Create a new GitHub repository and upload every file in this folder, including `.github`, `hamy graphics.png`, and `index.htm`.
2. In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, then select `main` and the root folder.
3. Rename `index.htm` to `index.html` before publishing, because GitHub Pages uses `index.html` as the homepage file.

## 2. Authorize Instagram

1. Change `@hamy_graphics` to a Professional (Business or Creator) Instagram account.
2. Create a Meta Developer app and add the Instagram API with Instagram Login product.
3. Authorize your Instagram account and generate an access token allowed to read your account media. Meta's API documentation is at https://developers.facebook.com/docs/graph-api/reference/shadow-ig-user/media/.
4. Note your Instagram User ID. This is not your username.

## 3. Add GitHub repository secrets

Open **Settings → Secrets and variables → Actions** in the repository, then create:

- `INSTAGRAM_USER_ID` — the Instagram User ID from Meta.
- `INSTAGRAM_ACCESS_TOKEN` — your Meta access token.

Never paste the token into the HTML, JavaScript, issues, or public repository.

## 4. Test the sync

Open **Actions → Refresh Instagram gallery → Run workflow**. When it finishes, `instagram-feed.json` will update and your newest posts will appear on the live site. Scheduled GitHub Actions run about hourly; a manual run can update the gallery sooner.
