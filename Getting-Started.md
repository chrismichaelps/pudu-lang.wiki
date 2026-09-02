<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Getting Started

```text
GHC 9.10+ · Cabal 3.12+
```

Status: compiler, interpreter, REPL, formatter, documentation tools, and LSP implemented.

## Build and test

From the repository root:

```bash
cabal build all
cabal test all --test-show-details=direct
```

Run a command without installing:

```bash
cabal run pudu -- check path/to/Main.pudu
cabal run pudu -- run path/to/Main.pudu
```

## Install or refresh

Development builds currently share version `0.1.0.0`, so version text cannot prove that the shell
or editor found the current compiler. Install to a known directory and verify behavior:

```bash
mkdir -p "$HOME/.local/bin"
cabal install exe:pudu --installdir="$HOME/.local/bin" --overwrite-policy=always
export PATH="$HOME/.local/bin:$PATH"
hash -r
test "$(command -v pudu)" = "$HOME/.local/bin/pudu"
pudu check test-fixtures/tooling/RecentLanguage.pudu
node test/lsp-session.mjs "$(command -v pudu)"
```

## A minimal program

```pudu
module Main

export fn main() -> Int {
  print("hello from Pudu")
  0
}
```

```bash
pudu check Main.pudu
pudu run Main.pudu
```

An exported `main` is the program entry point. An integer result becomes the process exit status;
unit prints nothing; another returned value is rendered.

## Interactive use

```text
$ pudu
puduci> 1 + 1
2
puduci> :t "hello"
"hello" :: Str
```

Use `:?` for commands. See [CLI REPL And Documentation](CLI-REPL-And-Documentation).

The [Worked Programs](Worked-Programs) appendix continues with complete modules for failure,
patterns, sets, and task scopes.

## Related

- [Language Surface](Language-Surface)
- [Language Server And VS Code](Language-Server-And-VS-Code)
- [Diagnostics And Formatting](Diagnostics-And-Formatting)
- [Worked Programs](Worked-Programs)
