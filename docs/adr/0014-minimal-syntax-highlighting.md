# ADR-0014: Minimal Syntax Highlighting

## Status

Accepted

## Context

Code blocks are highlighted with Prism
through `@11ty/eleventy-plugin-syntaxhighlight`,
with colors defined in `syntax.css`.

An accessibility check reported that several code tokens in light mode
were below the WCAG AA required contrast ratio of 4.5:1.

The palette colored nearly every token type,
so code looked busy and the colors carried little meaning.

Nikita Prokopov (Tonsky) argues in
[“I am sorry, but everyone is getting syntax highlighting wrong”](https://tonsky.me/blog/syntax-highlighting/)
for highlighting only what helps you read code,
and his Alabaster color scheme follows those rules.

I'm using Alabaster in my own coding,
so using it on the blog feels natural.

Alabaster has no port for Prism or other web highlighters
(see the [list of ports](https://github.com/tonsky/sublime-scheme-alabaster#variations)),
but it uses only a few colors,
so using custom colors is feasible.

## Decision

Highlight code after Alabaster's principles, in my own `syntax.css`:

- Color only comments, strings, constants and declarations.
- Highlight comments.
- Dim punctuation slightly.
- No italics or bold.

Colors come from the [Zed port of Alabaster](https://github.com/tonsky/zed-theme-alabaster),
which has both a light and a dark variant.
In light mode, comments, strings and declarations get a pale background tint.
In dark mode, tokens use text color only.
The code block's own text, background and punctuation colors stay as they were.

Prism tags function calls and function definitions with the same `function` class,
so the function name in the `function fName()` declaration is not highlighted.
Only classes that mark declarations get the definition color.
Prism's Python grammar only uses `function` for the name after `def`,
so `function` is highlighted within Python code blocks.

Every highlighted token must reach 4.5:1 against its background in both color schemes.

### Options Considered

**Darken the failing colors in the existing palette.**
This was the smallest change:
five light-mode primitives, each darkened just past 4.5:1 with its hue kept,
but the colors would be hard to tell apart,
and the code would have stayed as busy as before.

**Switch to a ready-made Prism theme.**
Ready-made themes still have to be checked for contrast;
Prism's own default theme also fails AA.
A third-party theme would also bring its own colors,
which would have to be rewritten into my tokens in `colors.css`
to keep dark mode and the rest of the site consistent.
There is no Prism port of Alabaster to switch to.

**Switch to [Shiki](https://shiki.style/).**
Shiki uses VS Code's grammars,
so it tells definitions from calls as accurately as an editor,
and it can load VS Code themes such as Alabaster directly,
but it writes an inline `style` attribute on every token instead of CSS classes,
with dark mode as a second set of inline CSS variables.
That makes the HTML larger and works against the color tokens in `colors.css`.
It is also a much larger dependency,
and its markdown-it plugin needs asynchronous setup in Eleventy.
Reconsider Shiki if there are many more Python and JavaScript examples in the future.

**Switch to [highlight.js](https://highlightjs.org/).**
highlight.js uses CSS classes like Prism,
and has separate scopes for function definitions and calls
(`title.function` and `title.function.invoke`).
Its grammars are simpler than Shiki's,
and it may miss other things Prism gets right,
such as shell variable assignments.

**Use Tree-sitter.**
Tree-sitter parses code most precisely
and is what the Zed port of Alabaster is built on.
It needs native Node bindings and has no mature Eleventy integration.

Most code on the site is shell, which Prism handles well,
so the misses below are rare enough to keep Prism.

## Consequences

- All code tokens pass WCAG AA.
- Code blocks are calmer,
  and a color means one thing.
- Declarations are highlighted only where Prism marks them as declarations.
  Some stay plain:
  - JavaScript function declarations, such as `function render() {}`,
    because Prism gives the name the same class as a call
    (so the CSS can't tell these apart and I don't want to highlight calls).
  - JavaScript variable declarations, such as `const count = 0`,
    because Prism gives the name no class at all.
  - Python name assignments don't have a class.
- New languages may tokenize declarations under other class names,
  which then need adding to `syntax.css`.
- The light-mode background tints are a first take and may be revisited:
  a cooler color scheme might fit the overall site style better.
