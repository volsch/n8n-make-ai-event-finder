# Building an AI-Powered Event Finder: n8n vs Make with OpenAI

This tutorial compares two workflows for finding cultural events in Barcelona.
Both fetch listings from Esdeveniments.cat, use OpenAI to score new events
against the reader’s interests, and send matches scoring 70 or higher to Telegram.
The [article source](index.md) includes the configuration steps and results of
manual tests in n8n and Make.

## Preview locally

With Jekyll already installed, run this from the project directory.

```sh
jekyll serve --host 127.0.0.1 --baseurl ""
```

Open [the local preview](http://127.0.0.1:4000). If you use an existing
Bundler-managed Jekyll installation, run the command with `bundle exec` from
that environment. [GitHub's local Jekyll setup guide](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll)

## Screenshots

The [five screenshots](assets/images/) show both workflow canvases, the OpenAI
configuration in each platform, and a Telegram recommendation from Make.
Select a screenshot on the rendered page to open the full-resolution image.

## Publish with GitHub Pages

To publish the site, open **Settings → Pages** in the GitHub repository.
Select **Deploy from a branch**, then choose the branch
and **/ (root)** as the publishing source. Use the project URL shown under
Pages to verify the article and screenshot links after deployment.
[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
