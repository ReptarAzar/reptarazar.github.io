```jekyll build --watch```
The current folder will be generated into ./_site, watched for changes, and regenerated automatically.


## chris-azar.com

`7.0/` is chris-azar.com. Pushing a change to it on master publishes it, and then the workflow checks that every live file matches (`.github/workflows/site.yml`). Don't edit the site in cPanel: the next publish overwrites it.

- **Publish again by hand:** `gh workflow run site --ref master`
- **A new version folder:** change `7.0` everywhere it appears in the workflow.
- **Not uploaded:** `source-files/`, `package.json` and the webpack files.
- **Deleting a page:** the workflow never deletes anything on the host. Delete the file in cPanel too.
- **getpackrat.app** uses `css/style.css` and `js/cursor.js` from this site, so changes to them show there too.
- **The key:** the `SITE_DEPLOY_KEY` secret is an SSH key made only for this. All it can do on the host is put files in this site's folder.
