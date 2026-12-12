---
layout: default
title: Publishing docs
order: 5
---
# Maintain the documentation

The README is the repository overview. The site contains walkthroughs that
readers can follow from a clean checkout. Update both when a command changes.

## Add a guide

Create a Markdown file under `docs/`. Begin with the following metadata,
then add a heading and the steps readers should follow.

```yaml
---
layout: default
title: Testing a feature
order: 6
---
```

The shared layout builds navigation from the title and order. Use a relative
link such as `checks.html` between site pages. Link to the Markdown source
when referring to a guide from the repository README.

## How publishing works

[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
builds this site from the `/docs` folder on `main`. Jekyll converts Markdown
into HTML using `_layouts/default.html`. The stylesheet controls spacing,
navigation and code samples. The project path lives in `_config.yml`.

Run `./harness/check` and review the diff for private information before
publishing. After the change reaches main, check the
[Pages build](https://github.com/Papersboys/harness-starter/actions)
and open the changed page. Confirm navigation and examples still work.
The local harness checks text files and examples. It does not render Jekyll.
