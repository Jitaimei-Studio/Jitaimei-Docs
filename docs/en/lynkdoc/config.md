---
order: 5
---

# Configuration File Reference

All site behavior is controlled by `config.json` in the root directory. Missing keys automatically use default values, so even `{}` builds a usable site.

## Site Information

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | string | `"LynkDoc"` | Site name, displayed in the navigation bar |
| `titleTemplate` | string | `""` | `<title>` template; when empty, uses "Page Title \| Site Name" |
| `description` | string | `""` | Default meta description |
| `lang` | string | `"en-US"` | `<html lang>` for the default language |
| `srcDir` | string | `"docs"` | Source directory |
| `outDir` | string | `"dist"` | Output directory |
| `srcExclude` | string[] | `["README.md"]` | Filenames or `prefix/` directories to skip |

## Behavior Switches

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `appearance` | `"auto"`/`"light"`/`"dark"` | `"auto"` | Initial color scheme |
| `navSuffixHtml` | boolean | `true` | Whether generated links keep the `.html` suffix |
| `copyMarkdown` | boolean | `true` | Whether to show "View Markdown" |
| `minify` | boolean | `true` | Whether to minify the built-in CSS and JS |

## Custom Head

```json
{
  "head": {
    "favicon": "/logo.png",
    "custom": [
      "<meta name=\"keywords\" content=\"documentation, markdown\">",
      "<link rel=\"stylesheet\" href=\"https://example.com/extra.css\">"
    ]
  }
}
```

Fragments in `custom` are inserted verbatim into each page's `<head>` and can be used for SEO, analytics scripts, or additional stylesheets.

## Theme

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `brand` | string | `"#3451b2"` | Theme color in light mode |
| `brandDark` | string | `"#a8b1ff"` | Theme color in dark mode |
| `logo` | string | `""` | Navigation bar logo; may be relative to `srcDir` or an absolute URL |
| `logoDark` | string | `""` | Logo used in dark mode |
| `logoText` | string | `""` | Text displayed to the right of the logo |
| `fontFamily` | string | `""` | Override font settings |
| `codeLineNumbers` | boolean | `false` | Show line numbers for all code blocks |

## Navigation Bar

```json
{
  "nav": [
    { "text": "Guide", "link": "/guide/intro", "activeMatch": "^/guide/" },
    { "text": "Links", "items": [
      { "text": "GitHub", "link": "https://github.com/Jitaimei-Studio/LynkDoc" }
    ] }
  ]
}
```

`activeMatch` is a regular expression used to match the current route. Items without a `link` are rendered as a dropdown menu.

## Sidebar

| Value | Behavior |
| --- | --- |
| `"auto"` | Generated automatically from the directory structure (default) |
| `false` or `[]` | Do not show a sidebar |
| `[...]` | Use one manual sidebar for the entire site |
| `{ "/guide/": [...] }` | Configure sidebars by route prefix |

When generated automatically, `sidebarScope` determines the scope of the sidebar:

| Value | Behavior |
| --- | --- |
| `"all"` | List all directories for the current language (default) |
| `"section"` | List only the top-level directory containing the current page; for example, `/guide/example` shows only documents under `guide/` |

A directory's `index.md` that contains only front matter and no body text does not appear as a sidebar entry; it is used only to name a group:

```markdown
---
sidebarText: Guide
---
```

Manual entries have the following structure:

```json
{
  "text": "Guide",
  "collapsed": false,
  "items": [
    { "text": "Quick Start", "link": "/guide/intro" },
    { "text": "Advanced", "items": [{ "text": "Deployment", "link": "/guide/deploy" }] }
  ]
}
```

Per-page controls are set in front matter:

```yaml
---
order: 2          # Sort weight within the same group
sidebar: false    # Hide from the sidebar
sidebarText: API  # Name shown in the sidebar
---
```

## Outline and Footer

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `aside` | boolean | `true` | Whether to show the right-hand outline |
| `outline.level` | number[] | `[2, 3]` | Heading levels included in the outline |
| `outline.label` | string | `""` | Custom outline title |
| `docFooter.prev` / `.next` | boolean | `true` | Whether to show previous / next page links |
| `footer.show` | boolean | `true` | Whether to show the footer |
| `footer.message` / `.copyright` | string | `""` | Footer text (HTML supported) |
| `lastUpdated` | boolean | `false` | Whether to show the file modification time |

## GitHub

```json
{
  "github": {
    "enabled": true,
    "repo": "Jitaimei-Studio/LynkDoc",
    "branch": "main",
    "navButton": true
  }
}
```

The edit link is assembled from `repo`, `branch`, `srcDir`, and the file path. If you use another code hosting platform, you can override `editLink.pattern` with the `:path`, `:repo`, and `:branch` placeholders:

```json
{ "editLink": { "pattern": "https://git.example.com/-/edit/main/:path" } }
```

## Internationalization

```json
{
  "i18n": {
    "enabled": true,
    "defaultLocale": "en",
    "locales": {
      "en": { "label": "English", "lang": "en-US" },
      "zh-cn": { "label": "Simplified Chinese", "lang": "zh-CN", "nav": [], "footer": {} }
    }
  }
}
```

The default language is output to the site root, while other languages are output to `/<code>/`. Each language directory can override `nav`, `sidebar`, `footer`, `theme`, and `ui`.

## Search

```json
{ "search": { "enabled": true, "placeholder": "Search documentation" } }
```

Each language generates its own index (`assets/search-index-<code>.json`), which is loaded on demand. No overhead is incurred until the reader presses <kbd>Ctrl</kbd> + <kbd>K</kbd>.