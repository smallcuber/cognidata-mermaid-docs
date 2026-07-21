# Cognidata Mermaid Chart — documentation

Public documentation site for the **Cognidata Mermaid Chart** Ignition module.

📖 **<https://smallcuber.github.io/cognidata-mermaid-docs/>**

This repository contains **only documentation** — the module source lives in a separate private
repository. It's a [Jekyll](https://jekyllrb.com/) site using the
[just-the-docs](https://just-the-docs.com/) theme, built and hosted automatically by GitHub Pages
on every push to `main`.

## Editing

| File | Page |
|------|------|
| `index.md` | Home — overview, installing, requirements |
| `getting-started.md` | Adding the component, binding definitions to data |
| `properties.md` | Full property reference |
| `interaction.md` | Zoom & pan, download, security levels |
| `troubleshooting.md` | Symptom → fix table |
| `_config.yml` | Site title, theme, nav settings |

Edit the Markdown, commit, push. GitHub Pages rebuilds within a minute or two.

Page order in the sidebar is controlled by `nav_order` in each file's front matter.

Internal links use `{{ site.baseurl }}{% link page.md %}` — the `site.baseurl` prefix is required
because this is a project site served from a subpath, and Jekyll's `{% link %}` tag does not add it.

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve
```

## Related

- [Cognidata GraphQL documentation](https://github.com/smallcuber/cognidata-graphql-docs)
