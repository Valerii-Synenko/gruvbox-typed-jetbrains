# Gruvbox Typed

![Build](https://github.com/Valerii-Synenko/gruvbox-typed-jetbrains/workflows/Build/badge.svg)
[![Version](https://img.shields.io/jetbrains/plugin/v/36009.svg)](https://plugins.jetbrains.com/plugin/36009-gruvbox-typed)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/36009.svg)](https://plugins.jetbrains.com/plugin/36009-gruvbox-typed)

<!-- Plugin description -->
**Gruvbox Typed** is a dark [Gruvbox](https://github.com/morhetz/gruvbox) theme for JetBrains IDEs
with one extra trick for Python: names inside type hints always get the same, predictable colors.

Out of the box PyCharm colors built-in names inside annotations inconsistently: in one file `list[int]` can be
orange while `bool` next to it is yellow. Gruvbox Typed fixes that. Built-in types (`bool`, `list`, `dict`, `None`, ...)
always get the **Built-in type in type hint** color (orange), and classes (`AuthenticatedUser`, `UUID`, `Optional`, `T`, ...)
always get the **Type hint** color (yellow).

What's included:

- **Gruvbox Typed Dark** UI theme on the Gruvbox Dark Medium palette.
- **Gruvbox Typed Dark Medium** editor color scheme: general code, Python, Kotlin/Java, JavaScript/TypeScript,
  JSON, YAML, Markdown, SQL, console and VCS diffs.
- **Gruvbox Typed Dark Hard** UI theme and color scheme: the same colors on the darker Gruvbox hard background (`#1d2021`).
- **Python type hint highlighting** for parameter, return and variable annotations, `Optional[...]`, `X | None`,
  nested generics, string annotations (`"Foo"`), `TypeAlias`, `type X = ...` and PEP 695 generics (`def f[T](x: T) -> T`).
  Available wherever the Python plugin is installed (PyCharm, IntelliJ IDEA with Python, ...).
- **File icons** with the Gruvbox Typed themes: AI assistant folders (`.claude`, `.codex`, `.cursor`, `.gemini`,
  `.junie`, `.windsurf`), uv (`uv.lock`, `uv.toml`), Poetry (`poetry.lock`, `poetry.toml`),
  Ruff (`ruff.toml`, `.ruff.toml`), ty (`ty.toml`), Pyrefly (`pyrefly.toml`), `.gitignore`,
  `.pre-commit-config.yaml`, `.pre-commit-hooks.yaml`, MCP configs (`*.mcp.json`), `CLAUDE*.md`, GitLab folders
  (`.gitlab*`), GitLab CI (`*.gitlab-ci.yml`) and `README.md`.

Both colors can be changed in <kbd>Settings</kbd> | <kbd>Editor</kbd> | <kbd>Color Scheme</kbd> | <kbd>Python Type Hints</kbd>
and work with any color scheme (they fall back to the scheme's built-in name and class reference colors).
<!-- Plugin description end -->

## Screenshots

### Gruvbox Typed Dark Medium

| Before: type hint colors off                | After: Gruvbox Typed                      |
|---------------------------------------------|-------------------------------------------|
| ![Before](.github/readme/python-before.png) | ![After](.github/readme/python-after.png) |

### Gruvbox Typed Dark Hard

| Before: type hint colors off                     | After: Gruvbox Typed                           |
|--------------------------------------------------|------------------------------------------------|
| ![Before](.github/readme/python-before-hard.png) | ![After](.github/readme/python-after-hard.png) |

Before, `dict`, `list`, `int` and `tuple` inside annotations come out orange while the equally built-in `str` and `bool` are yellow.
After, built-in types are always orange and classes are always yellow.

The images are rendered from [`demo/type_hints.py`](demo/type_hints.py) by
`./gradlew test --tests '*ReadmeScreenshotsTest*' -Pscreenshots` with the bundled color schemes.
Test projects have no Python SDK, so the test marks built-in names the way PyCharm does.

## Installation

- Using the IDE built-in plugin system:

  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "Gruvbox Typed"</kbd> >
  <kbd>Install</kbd>

- Using JetBrains Marketplace:

  Go to [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36009-gruvbox-typed) and install it by clicking the <kbd>Install to ...</kbd> button in case your IDE is running.

- Manually:

  Download the [latest release](https://github.com/Valerii-Synenko/gruvbox-typed-jetbrains/releases/latest) and install it using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>

Then select a theme in <kbd>Settings</kbd> | <kbd>Appearance & Behavior</kbd> | <kbd>Appearance</kbd> | <kbd>Theme</kbd>:

| UI theme                    | Editor color scheme switched on with it | Background |
|-----------------------------|-----------------------------------------|------------|
| **Gruvbox Typed Dark**      | **Gruvbox Typed Dark Medium**           | `#282828`  |
| **Gruvbox Typed Dark Hard** | **Gruvbox Typed Dark Hard**             | `#1d2021`  |

Both color schemes can also be picked on their own, with any UI theme, in <kbd>Settings</kbd> | <kbd>Editor</kbd> | <kbd>Color Scheme</kbd>.

## Configuration

| What                                    | Where                                                                                    |
|-----------------------------------------|------------------------------------------------------------------------------------------|
| Classes in type hints                   | <kbd>Editor</kbd> \| <kbd>Color Scheme</kbd> \| <kbd>Python Type Hints</kbd> \| **Type hint** |
| Built-in types in type hints            | Same page \| **Built-in type in type hint**                                               |
| Turn type hint coloring off             | Same page: uncheck **Inherit values from** and leave **Foreground** empty for both keys  |
| Built-in names outside type hints       | <kbd>Editor</kbd> \| <kbd>Color Scheme</kbd> \| <kbd>Python</kbd> \| **Built-in name**    |

What counts as a type hint:

```python
def f(x: bool | None, ids: list[int]) -> "AuthenticatedUser": ...   # parameters, return, string annotations
count: dict[str, list[int]] = {}                                      # variable annotations
UserId: TypeAlias = int                                               # explicit type aliases
type Pair[T] = tuple[T, T]                                            # PEP 695 aliases
def first[T: Hashable](items: list[T]) -> T: ...                      # PEP 695 type parameters
x = []  # type: list[int]                                             # type comments
```

Values that merely appear inside annotations, such as the `Field(gt=0)` call in `Annotated[int, Field(gt=0)]`, keep their usual colors.
Errors and warnings (unresolved references, unused imports) are still drawn on top of the type hint colors.

## How it works

Inside an annotation PyCharm puts two highlighters on a built-in name like `bool`: `PY.ANNOTATION` and
`PY.BUILTIN_NAME`. Both cover the same range on the same highlighting layer, so the visible color depends on
the order of the highlighters. That is why built-ins inside type hints change color unpredictably.

Gruvbox Typed registers a Python annotator that marks names inside type hints with its own text attributes keys:
`PY_BUILTIN_TYPE_HINT` for classes of Python's `builtins` module and `None`, `PY_TYPE_HINT` for everything else.
It uses `HighlightSeverity.TEXT_ATTRIBUTES`, which puts the highlighter one layer above syntax highlighting and
below warnings and errors, so the type hint colors always win and unresolved or unused references still show.
The annotator only looks at syntax and never resolves references (built-ins are recognized by name),
so it is cheap and also runs while the IDE is indexing.

## Development

```shell
./gradlew test       # annotator, priority and resource tests
./gradlew runIde     # PyCharm with the plugin and the demo/ file
./gradlew buildPlugin
```

The Dark Hard theme and color scheme are generated from the Dark / Dark Medium sources at build time
(`generateHardVariants` in `build.gradle.kts`), so edit only `GruvboxTypedDark.theme.json` and `Gruvbox Typed Dark Medium.xml`.

Requires JDK 21. The plugin is built against PyCharm 2026.3 and supports IDE builds 252 (2025.2) and newer.

### Releasing

1. First release: run `./gradlew buildPlugin` and upload `build/distributions/gruvbox-typed-jetbrains-<version>.zip`
   manually at [plugins.jetbrains.com](https://plugins.jetbrains.com/plugin/add) (done for 0.1.0, Marketplace ID `36009`).
2. Next releases: create a [Marketplace token](https://plugins.jetbrains.com/author/me/tokens) and store it as the
   `PUBLISH_TOKEN` repository secret. Optionally add `CERTIFICATE_CHAIN`, `PRIVATE_KEY` and `PRIVATE_KEY_PASSWORD`
   for [plugin signing](https://plugins.jetbrains.com/docs/intellij/plugin-signing.html).
3. Bump `pluginVersion` in `gradle.properties` and describe the changes under `[Unreleased]` in `CHANGELOG.md`.
   Every push to `main` builds the plugin and creates a draft GitHub release. Publishing that draft runs the
   Release workflow, which calls `./gradlew publishPlugin` and opens a PR with the updated changelog.

## Credits

- Gruvbox palette: [morhetz/gruvbox](https://github.com/morhetz/gruvbox) by Pavel Pertsev, MIT License.
- Inspired by [jdinhify/vscode-theme-gruvbox](https://github.com/jdinhify/vscode-theme-gruvbox).
- uv, Poetry, Ruff, Pyrefly and `.gitignore` icons, folder shape: [IntelliJ Community](https://github.com/JetBrains/intellij-community) by JetBrains, Apache 2.0 License.
- `.pre-commit-config.yaml` icon: based on the [pre-commit](https://pre-commit.com) logo.
- MCP icon: based on the [Model Context Protocol](https://modelcontextprotocol.io) logo. GitLab icons: the
  [GitLab](https://about.gitlab.com/press/press-kit/) tanuki logo.
- `CLAUDE.md` icon: the Claude logo by Anthropic.
- AI assistant badges are simplified drawings that only mark the tool's folder. All product names and marks belong
  to their owners, and this plugin is not affiliated with them.

## License

[MIT](LICENSE)

---
Plugin based on the [IntelliJ Platform Plugin Template][template].

[template]: https://github.com/JetBrains/intellij-platform-plugin-template
