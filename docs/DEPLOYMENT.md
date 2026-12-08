# Deployment

Every push to `main` runs `.github/workflows/deploy.yml`, which checks the files and publishes the site to GitHub Pages.

**Check a deployment:** repository > **Actions** tab > open the newest run. A green tick means it is live. A red cross means open the run and read the red line; a message beginning `ERROR:` says exactly what is wrong (usually a song listed in `tracks.json` that is missing from `music/`).

**Update later:** change files in GitHub Desktop, type a short summary, click **Commit to main**, then **Push origin**.

**Roll back:** on GitHub, open **Pull requests > Closed**, open the pull request you want to undo, click **Revert**, then **Create pull request**, then **Merge pull request**. If you pushed straight to `main`, open **Commits**, click the commit, then **Revert**.

**Custom domain:** repository > **Settings > Pages > Custom domain**. Type the domain, **Save**, then add the DNS records GitHub shows at your domain provider.
