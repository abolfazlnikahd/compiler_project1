# compiler_project1

Front end for **B-Minor**, written in C++17: a hand-written lexer, a recursive-descent
parser with error recovery, an AST, and an AST-aware syntax highlighter (ANSI and HTML).

## Build and test

```sh
make          # builds ./bminor
make test     # runs tests/run_tests.sh
```

## Usage

```sh
./bminor [options] <file.bm | ->
```

| Option | Description |
|---|---|
| `--ansi` | Print ANSI-colored source (default when nothing else is selected) |
| `--html <file>` | Write a standalone HTML/CSS page |
| `--tokens` | Print the token stream |
| `--ast` | Print the abstract syntax tree |

Exit status: `0` no diagnostics, `1` lexical/syntax errors reported, `2` usage or I/O error.

## Layout

```
src/         token model, lexer, AST, parser, highlighter, CLI
tests/       valid/ and invalid/ samples, run_tests.sh
examples/    generated HTML output
docs/        formal token and grammar specification (GRAMMAR.md)
```
