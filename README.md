# GitHub Dark for Orca

A dark application theme inspired by GitHub's default dark palette, with matching terminal colors.

Select **GitHub Dark** in Appearance settings for the app and in terminal theme settings
for matching ANSI colors. Includes syntax colors for source files and Markdown.

The interface sits on a neutral gray, lighter than GitHub's blue-black canvas.
The page and the editor are `#1e1e1e`. Cards, muted surfaces and the sidebar are
`#262626`. Secondary controls use `#333333`, so buttons such as **AI Fix** stay
visible on those panels, including their translucent hover state. Selection is
`#404040`, the same gray family, instead of GitHub's blue wash. Body text is `#e6e6e6`.

Muted text uses `#9e9e9e`, which clears 4.5:1 on the secondary surface. The primary
button stays `#1f6feb` with white text. Syntax colors stay the GitHub Dark Default set.

Chat uses the same gray step: your messages sit on `#333333`, links are `#58a6ff`,
and added or removed lines use `#3fb950` and `#ff7b72`. Orca paints code blocks inside
chat with its own VS Code Dark+ highlighter, not this theme's syntax list, so those
snippets keep that built-in coloring on the chat canvas.

## Install

This theme is listed in the Orca community catalog. Install it from the plugin page:
https://www.onorca.dev/plugins/albuquerquesz/orca-github-dark-theme

Then select the theme in Appearance settings and in the terminal theme settings.

The source of the colors is `themes/*.json` and `terminal/*.json`. The hex values in
this README are for reference only.

Maintainer note: the release tag is an annotated `vX.Y.Z` that matches `version` in
`orca-plugin.json`. Create a new tag for each version and never move an existing tag.

## Attribution

Adapted for Orca from the [GitHub Dark Default upstream project](https://github.com/primer/github-vscode-theme).
The Orca token mapping is maintained here; this is an unofficial port.
Upstream MIT notices are included in [LICENSE](LICENSE).
