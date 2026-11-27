# Welcome Home Band website

Static rebuild of the band’s Squarespace site for GitHub Pages. The site includes Home, Join/Contact, Policies, Finances, and Calendar. There are no build dependencies.

## Preview locally

Run `python3 -m http.server 8000` from the repository root and visit `http://localhost:8000/`.

## GitHub Pages

Commit and push the site files to `main`, including `.nojekyll`. In the repository’s **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and click **Save**.

The site will be available at [pinksaxplayer.github.io/WelcomeHomeBandWebsite/](https://pinksaxplayer.github.io/WelcomeHomeBandWebsite/). Navigation and assets use relative paths so they work under that repository URL.

The Google membership form and calendar use the links from the saved site.
