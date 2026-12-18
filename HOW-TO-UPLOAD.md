# Sonia Bhalotra site (Academic Pages version)

## Put it online
1. Start from an empty repository. Easiest: on GitHub open your old repo, Settings, scroll to the bottom, "Delete this repository". Then create a new public repo named exactly `aryanpandey742.github.io`.
2. Unzip. On the new repo page click "uploading an existing file". Select everything inside the unzipped folder (all files AND folders) and drag it into the browser. Commit.
3. The `.github` folder is hidden on a Mac. In Finder press Cmd+Shift+. (full stop) to show it, and make sure it gets dragged in too. If it doesn't upload: Add file, Create new file, name it `.github/workflows/jekyll.yml`, and paste in the contents of that file.
4. Settings, Pages, "Build and deployment", Source: choose **GitHub Actions**.
5. Open the Actions tab. When the run shows a green tick (2 to 3 minutes) the site is live at https://aryanpandey742.github.io

## Where to change things
- One paper = one file in `_publications/`. Copy any file, change the text at the top, save. `category:` is published / working / progress / chapters. `topics:` uses the keys in `_data/topics.yml`. `highlight: true` puts it on the home page.
- Bio: `_pages/about.md`
- News & honours: `_data/news.yml`. Positions: `_data/positions.yml`
- Grants: `_data/grants.yml`. Blogs/media: `_data/media.yml`. Keynotes: `_talks/`
- Name, email, sidebar links: `_config.yml`
- Photo: replace `images/profile.png`
- Colours and fonts: `_sass/layout/_sonia.scss`

Every edit you commit rebuilds the site automatically.
