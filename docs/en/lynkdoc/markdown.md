---
order: 4
---

# Markdown Support

LynkDoc aims to match VitePress's Markdown dialect. This page is a live test case: everything you see is generated from files under `docs/`.

[[toc]]

## Headings and Anchors

Every heading generates an id, a hover anchor, and an entry in the right-hand outline. Duplicate headings automatically receive a numeric suffix.

### Level 3 Heading

#### Level 4 Heading

You can also specify an id manually:

```markdown
## Custom ID {#my-anchor}
```

## Links

Internal links are rewritten as relative URLs, so they resolve correctly from any directory:

- Markdown file: [Quick Start](./intro.md)
- Root-relative path: [Configuration Reference](/reference/config)
- Anchor: [Jump to the code block](#code-blocks)
- External link: [vitepress.dev](https://vitepress.dev)

## Images

Images are inline with body text by default. They are copied alongside source files and referenced by relative path:

This is a sentence with an inline image ![A generated illustration](./pic2.png); the image follows the text, and the remaining content continues after it.

To center an image on its own, add `{.center}` after the image:

![Centered illustration](./pic2.png){.center}

You can also center any content inside a `::: center` container:

::: center
![Illustration centered with a container](./pic2.png)
:::

## Code Blocks

Fenced code is highlighted at build time. The language name may be omitted; unrecognized languages fall back to plain text.

```python
def fib(n: int) -> int:
    """Return the nth Fibonacci number."""
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

### Line Numbers

Add `:line-numbers` after the language to show line numbers, or use `:no-line-numbers` to disable them:

```js{2-3}:line-numbers
export function greet(name) {
  const message = `Hello, ${name}!`;
  console.log(message);
  return message;
}
```

### Highlighting Specific Lines

`{2,4-5}` highlights single lines or ranges:

```ts{2,4-5}
const options = {
  srcDir: 'docs',
  cache: false,
  minify: true,
  clean: true,
};
```

### Focus and Diff Markers

`// [!code focus]`, `// [!code --]`, `// [!code ++]`, `// [!code warning]`, and `// [!code error]` can be written directly inside code:

```js
const config = load('config.json'); // [!code focus]
const output = 'dist'; // [!code ++]
const legacy = 'build'; // [!code --]
```

## Code Groups

A tabbed example like those in VitePress:

::: code-group

```bash [Install]
pip install -r requirements.txt
```

```bash [Build]
python main.py
```

```bash [Preview]
python main.py --serve --port 8080
```

:::

## Custom Containers

::: tip Note
Containers support inline Markdown, such as `code`, **bold text**, or [links](./deploy.md).
:::

::: info
The `info` container uses a blue accent color.
:::

::: warning Note
Always quote attribute values to avoid parsing ambiguity.
:::

::: danger Dangerous Operation
If CI builds automatically, do not commit `dist/` to the repository.
:::

::: details Click to Expand
Collapsible content also works and supports nested Markdown:

- First item
- Second item

```js
console.log('inside a details block');
```
:::

## Tables

| Feature | VitePress | LynkDoc |
| --- | :---: | :---: |
| Markdown rendering | ✅ | ✅ |
| Custom containers | ✅ | ✅ |
| Code groups | ✅ | ✅ |
| Local search | ✅ | ✅ |
| Build runtime | Node.js | Python |

## Lists

1. Ordered list
2. Preserves numbering
   - Supports nesting
   - Supports two levels

- Unordered list
- Mix freely

Task lists use GFM checkbox syntax; checked state is displayed read-only:

- [x] Single-command build
- [x] Site-wide relative paths
- [ ] Native task lists
- [ ] Your to-do items

## Strikethrough

Wrap text in two tildes to add strikethrough. Other inline Markdown continues to work inside:

~~This sentence is outdated.~~

~~**Bold** text can also be struck through.~~ A single ~tilde~ is left as-is.

## Math

Formulas are typeset with KaTeX. The runtime, stylesheets, and fonts are bundled locally with the site, so formulas render correctly offline or when deployed to any subdirectory.

Inline formulas use a single dollar sign: $E = mc^2$ and $\frac{a + b}{2}$.

Block formulas use double dollar signs on their own lines:

$$
\int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
$$

You can also write `$$ ... $$` within a paragraph: $$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

## Mermaid Diagrams

Fenced code blocks marked `mermaid` are rendered in the browser by the locally bundled Mermaid runtime, with no network connection required:

```mermaid
graph LR
  A[Markdown] --> B[LynkDoc]
  B --> C[Static HTML]
```

Only pages containing formulas or diagrams load KaTeX and Mermaid; all other pages stay lightweight.

## Badges

Inline badges are useful for version information:

### New in v0.1 <Badge type="tip" text="stable" />

Two other styles are available, `warning` and `danger`: <Badge type="warning" text="beta" />

## Emoji

Shortcodes are expanded at build time: :rocket: :sparkles: :fire: :tada:

## Blockquotes

> Documentation is a love letter you write to your future self.
>
> — Anonymous

## Footnotes

LynkDoc is a single-command builder[^1], and its output is fully static[^2].

[^1]: One command: `python main.py`.
[^2]: No server-side rendering and no hydration.

## Definition Lists

LynkDoc
: A static documentation site builder written in Python.

VitePress
: The project this theme benchmarks against and draws inspiration from.

## Inline HTML

Raw HTML is preserved as-is, so the following works:

<p style="padding: 12px 16px; border-left: 3px solid var(--vp-c-brand-1); background: var(--vp-c-bg-soft); border-radius: 6px;">
  HTML written here is output verbatim.
</p>