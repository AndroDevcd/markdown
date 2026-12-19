# markdown

CommonMark Markdown for [Sharp](https://github.com/AndroDevcd/Sharp): text to HTML, or to a tree of blocks and
inlines, with the GFM extensions (tables, strikethrough, task lists) and footnotes switched on by the caller, and
fenced code blocks handed to a handler of the caller's (where a diagram renderer plugs in). A port of
[markdown-it](https://github.com/markdown-it/markdown-it) - its block and inline rule engine, its renderer, its
HTML escaping and link normalization - with its table and strikethrough rules and the footnote and task-list
plugins. Written entirely in Sharp, no native code.

It passes all 652 examples of the [CommonMark specification 0.31.2](https://spec.commonmark.org/0.31.2/), and
markdown-it's own fixtures for what is ported; the suite is in `tests/`.

## Install

```
hone install github.com/androdevcd/markdown
```

```
import ( markdown )
```

Needs Sharp 0.8.0 or newer.

## Use

```
import ( std.io, markdown )

def main() {
    println(markdown.to_html("# Hello\n\nSome *Markdown* with a [link](https://example.org)."));
    // <h1>Hello</h1>
    // <p>Some <em>Markdown</em> with a <a href="https://example.org">link</a>.</p>

    doc := markdown.parse("# Title\n\nSee [the site](https://example.org \"Site\").\n\n## Second");
    doc.headings().at(0).text();      // "Title"      doc.headings().at(0).level  is 1
    doc.links().at(0).href;           // "https://example.org"     .title is "Site"
    doc.text();                       // "Title\nSee the site.\nSecond"
    doc.root.children.at(1).kind;     // "paragraph"
    doc.to_html();

    text := "| a | b |\n|---|---|\n| 1 | 2 |\n\n- [x] done ~~old~~ [^1]\n\n[^1]: a note\n\n```mermaid\ngraph TD; A-->B;\n```";
    html := markdown.render(text) {
        tables(); task_lists(); strikethrough(); footnotes();
        on_fence("mermaid") { "<div class=\"diagram\">" + escape(it) + "</div>" };
    };

    opts := new markdown_options().tables().strikethrough().html(false).xhtml(false);
    markdown.render("~~x~~ <b>raw</b>  \nnext", opts);   // <p><s>x</s> &lt;b&gt;raw&lt;/b&gt;<br>\nnext</p>
    markdown.parse(text, opts);

    r := markdown.renderer(opts);                          // the renderer's rules, one block per token kind
    r.rule("strong_open") { "<b>" };
    r.rule("strong_close") { "</b>" };
    r.render(markdown.tokens("**bold**", opts));           // <p><b>bold</b></p>
}
```

`markdown.to_html(text)` is CommonMark alone, with the specification's HTML: raw HTML passes through, `<br />`
and `<img ... />` close themselves. The options change that and switch the extensions on; each setting returns
the options, so they chain, and the same words work as a block on `markdown.render(text) { ... }` and
`markdown.parse(text) { ... }`:

| word | meaning |
|---|---|
| `tables()` | GFM tables |
| `strikethrough()` | `~~text~~` |
| `task_lists()` | `- [ ]` and `- [x]` items become check boxes (`<input type="checkbox">`, disabled) |
| `footnotes()` | `[^1]` with `[^1]: ...` definitions, and inline `^[notes]`; the notes are listed at the end |
| `all_extensions()` | all four |
| `html(false)` | raw HTML is written as text |
| `xhtml(false)` | `<br>`, `<hr>`, `<img ...>` without the slash |
| `breaks(true)` | a line end inside a paragraph is a `<br>` |
| `lang_prefix("")` | the class of a fence's language without `language-` in front |
| `nesting(n)` | how deep blocks and inlines nest (20) |
| `on_fence(lang) { it -> ... }` | the handler for ```` ```lang ```` blocks: the code in, the HTML of the whole block out |
| `on_fence() { code, info -> ... }` | a handler for every fence, with the info string; `""` leaves the block to the normal rendering |

The tree (`document`, `node`): `doc.root` is the document, every node has `kind` (`"heading"`, `"paragraph"`,
`"bullet_list"`, `"ordered_list"`, `"list_item"`, `"blockquote"`, `"code_block"`, `"fence"`, `"hr"`, `"html_block"`,
`"table"` ... `"text"`, `"em"`, `"strong"`, `"s"`, `"link"`, `"image"`, `"code_inline"`, `"softbreak"`, `"hardbreak"`),
`children`, and the attributes markdown-it's tokens carry: `level`, `info`, `content`, `href`, `title`, `src`,
`alt_text()`, `start`, `is_tight()`, `markup`, `label`, `line_start` / `line_end`. `doc.headings()`, `doc.links()`,
`doc.images()`, `doc.fences()`, `doc.find_all(kind)`, `node.text()`.

The token stream itself (markdown-it's `Token` objects, `kind`, `tag`, `nesting`, `attribute(name)`, `children` ...) is
`markdown.tokens(text, opts)`; `markdown.to_inline_html(text)` renders inline content without a `<p>`.
`markdown.escape(text)` escapes HTML.

## Tests

```
sharpc -P <this folder> -tests -run
```

53 tests in the groups `markdown.spec` (one test per section of the CommonMark specification, running its
examples: 652 in all, every one passing), `markdown.fixtures` (markdown-it's `tables.txt`, `strikethrough.txt`,
`commonmark_extras.txt`, `normalize.txt`, `xss.txt`, `fatal.txt`, `proto.txt` and markdown-it-footnote's
`footnote.txt`, from `tests/data`) and `markdown.api` (the tree, the options, the renderer rules, the fence
handlers, the task lists).

Nine of markdown-it's fixtures are not run, each named in the test with its reason: they need the typographer
(smart quotes, `---` as a dash) or linkify (bare URLs as links), which are not ported. One difference to
markdown-it is deliberate: an empty block quote is written as the specification has it, `<blockquote>\n</blockquote>`,
where markdown-it writes `<blockquote></blockquote>` (its own CommonMark runner normalizes the same difference).

## What is not here

- markdown-it's **typographer** (smart quotes, `(c)` `(tm)` `+-` `...` replacements, dashes) and **linkify** (bare URLs
  and e-mail addresses as links without `<...>`): not ported. The fixtures that need them are listed in
  `tests/fixtures.sharp`.
- The **plugin system** (`md.use`, the rulers with `before` / `after` / `enable` / `disable`): the rules are fixed and the
  extensions are switched on with the options. What can be replaced is the renderer, rule by rule
  (`markdown.renderer(opts).rule(kind) { ... }`), the way markdown-it's `renderer.rules` can.
- markdown-it's `highlight` option: a fence handler here answers the HTML of the whole block, it is not wrapped in
  `<pre><code>` for it. For syntax highlighting, build the `<pre><code>` yourself in the handler.
- The footnote plugin's `env.docId` prefix for the ids, and the task-list plugin's `enabled` / `label` options.
- `env` and `meta`: a token carries `meta_label`, `meta_id`, `meta_sub_id` as fields; there is no free-form bag.
- Source maps are kept for block tokens (`map_start`, `map_end`), not for inline ones (markdown-it has none there either).
- Case folding of reference labels follows JavaScript's `toLowerCase().toUpperCase()` through the standard library's
  Unicode tables plus the full mappings that matter (ß, İ, the ﬀ ﬁ ﬂ ﬃ ﬄ ﬅ ﬆ ligatures, a few Greek and Armenian
  forms); a letter with a special-case full mapping that is not in that list folds by its simple mapping.
- Not thread safe across one options object being configured from two threads at once; parsing itself keeps no
  shared state.

## License

Apache 2.0, see LICENSE. The ported sources' notices are in NOTICE: markdown-it and mdurl (Copyright (c) 2014
Vitaly Puzrin, Alex Kocharin, MIT), markdown-it-footnote (Copyright (c) 2014-2015 Vitaly Puzrin, Alex Kocharin, MIT),
markdown-it-task-lists (Copyright (c) 2016 Revin Guillen, ISC). The CommonMark specification's examples in
`tests/data/spec.json` are CC BY-SA 4.0 (John MacFarlane); they are test data only.
