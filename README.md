Step 1: Deploy the starter site (15 min)

Follow starter-site/README.md → Deploy to GitHub Pages.

The two things people get wrong:

Wrong repo name. It must be exactly <username>.github.io. harbor-pine or <username>.github.io-site publishes to a subpath or doesn't publish at all.
Wrong folder level. Open the starter-site folder first, select its contents, and drag those onto GitHub's upload page. Don't drag the starter-site folder itself. If you do, the site publishes at /starter-site/, the root returns 404, and your scan fails. index.html must sit at the repo root.
What to upload (seven items): index.html, about.html, contact.html, privacy.html, sitemap.xml, .nojekyll and the assets folder. Drag assets as a folder so assets/css and assets/js keep their paths. README.md is optional: it just becomes the repo's README.

Create .nojekyll in GitHub. In your repo, Add file → Create new file → name it .nojekyll → leave the content blank → Commit changes.

Check the upload: the repo's file list shows index.html at the top level, not inside a subfolder.

Check the site: open it in Chrome → DevTools (Cmd+Opt+I) → Application → Cookies → https://.github.io. You should see hp_analytics_id, hp_last_page and hp_ab_variant, plus hp_ad_click from the pixel.

It takes a few minutes for the site to go live after the commit.

See NotBatman's Repo for the example and the webpage for the Coffee Roaster here.
