# Nihal Singh Rai: portfolio website

Built by **Nihal Singh Rai**, Automation Developer · [Portfolio](https://nihalsinghrai.github.io) · [GitHub](https://github.com/nihalsinghrai) · [LinkedIn](https://www.linkedin.com/in/nihalsinghrai/)

Static site (HTML, CSS, JavaScript). No build step, no paid hosting.

**Live site:** https://nihalsinghrai.github.io/

## Files

```
index.html               Home page: hero, services, projects, process, stack, FAQ, contact
404.html                 Not-found page (noindex)
sitemap.xml              Sitemap: home, UAE dental demo, skin clinic demo (with image and video entries)
robots.txt               Crawl rules and sitemap link
llms.txt                 Plain-text summary of the site for AI tools
style.css                Stylesheet (used by the older pages)
main.js                  Small scripts
dental-clinic-demo.html  Interactive UAE dental demo (sample data, no real messages)
skin-clinic-demo.html    Interactive skin clinic demo (sample data, no real messages)
dental-demo.mp4          Project walkthrough video
skin-demo.mp4            Project walkthrough video
nihal-singh-rai-og.jpg   Share image (1200x630 recommended)
nihal-singh-rai-640.webp / nihal-singh-rai-900.webp   Profile photo
lead-scraper-workflow.png  Workflow screenshot
.nojekyll                Keeps GitHub Pages from ignoring files
.github/workflows/pages.yml   Deploys the site with GitHub Actions
```

## Deploy (GitHub Pages)

1. Repository name: `nihalsinghrai.github.io` (must match your username).
2. Settings > Pages > Source: **GitHub Actions**.
3. Upload or commit the files to the `main` branch.
4. The workflow publishes the site in about a minute. Check the Actions tab for a green tick.

Only add files that are meant to be public. Do not commit workflow exports, credentials, client data or private screenshots.

## Update the site

- Edit `index.html`, `404.html`, or the demo pages.
- Update `sitemap.xml` `lastmod` dates when a page changes.
- Commit to `main`. The workflow redeploys automatically.

## SEO setup

1. Google Search Console: add the URL-prefix property `https://nihalsinghrai.github.io/`.
2. Verify ownership. The HTML tag method is simplest: paste the tag into `<head>` of `index.html`, then commit.
3. Sitemaps: submit `sitemap.xml`.
4. URL Inspection: enter `https://nihalsinghrai.github.io/` and choose Request indexing.
5. Check structured data with Google's Rich Results Test.

Indexing and rankings are not guaranteed. They can take days or weeks after submission.

## Contact

The contact form currently opens an email draft to contact.nihalsinghrai@gmail.com. To send form submissions directly to email, add a form service such as Web3Forms, then set its access key in the form. Access keys are public by design, so never store a private secret in this site.

## Before publishing

- Replace the share image with a 1200x630 version if needed.
- Add real project screenshots where "Screenshot coming soon" is shown.
- Confirm the status labels on each project card.
- Confirm the Stack section tags (working or exploring).

## Notes

- Demo pages use sample data only. They do not send real WhatsApp messages.
- Project workflow files are not published in this repository.

## Contact details

- Email: contact.nihalsinghrai@gmail.com
- GitHub: https://github.com/nihalsinghrai
- LinkedIn: https://www.linkedin.com/in/nihalsinghrai/
- X: https://x.com/NIHALSINGHRAI_

© Nihal Singh Rai
