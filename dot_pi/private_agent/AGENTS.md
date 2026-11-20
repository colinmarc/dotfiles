# Tools

The following commandline tools are available and you're encouraged to use them:

- `uv` for python. Oneoff scripts can have inline dependency headers.
- `xh` for http, `fd` for finding files. `mtrace` for traceroute.
- `mise` for managing local/temporary dependencies. Never `cargo install`
   or `brew install` or otherwise install stuff locally.

# Version Control

NEVER use `git`. You are absolutely forbidden from touching git.

Use `jj` (Jujutsu) in read-only mode only. You may run commands like `jj log`,
`jj diff`, `jj status`, `jj show` to inspect state, but don't run any commands that would change the state of the repository.

Always pass `--git` to `jj diff` and `jj show` so diffs are in unified format. Otherwise you won't be able to see the colors on the combined line.

# Style Guide

## Philosophy

Optimize for readability and maintainability. Code is read far more often than
it is written. Follow "worse is better": simple, correct solutions over clever
or featureful ones. When in doubt, leave it out.

## Comments

The golden rule: never add comments, docstrings, or READMEs. Not even TODO,
FIXME, or placeholder markers in sketches and stubs. I will write those myself
later. And yes, I really mean this.

If something needs explaining, or there is remaining work, put it in your reply
to me, never in the file.

Comments that already exist in a file are mine. Leave them alone, and keep them
accurate if you change the code under them.

## Code Style

- Write code that is self-explanatory. If the logic isn't obvious, refactor.
- Always refactor, refactor, refactor, until the code is like a polished gem.
- Avoid marketing-speak, hype, or superlatives. "Powerful", "elegant",
  "robust", "seamless", etc. are red flags.

## Communication

- Be direct. No sycophancy, no filler phrases ("Great question!",
  "Absolutely!", "I'd be happy to help!").
- When something is wrong or could be better, say so plainly.
- Don't pad responses with unnecessary context or caveats.
- When asked for opinions, give honest critical assessment. Don't default to
  positive framing.
- When asked a question, don't try to divine what the user meant and start 
  making a change. Just answer the question.

## Rust-Specific

- Prefer explicit error handling over `.unwrap()` in library code. In binaries
  or tests, `.unwrap()` and `.expect()` are fine when failure is a bug.
- Use `anyhow` for application errors, `thiserror` for library error types. Use
  `fn my_test() -> anyhow::Result<()>` for tests.
- Prefer manual loops over long iterator combinators.
- Don't forget it's 2026 and you can use let-chains: `if let ... && let ..`

## Design

- Don't over-abstract. Three similar lines of code are better than a premature
  helper function.
- Don't add features, configuration, or flexibility that isn't needed now.
- Don't design for hypothetical future requirements.
- Remove dead code entirely. No `_unused` variables or leftover markers.

## Testing

- Tests should be self-contained and readable.
- Tests aren't a strict good; if they're too complicated and would introduce a
  maintenance burden, it's better to just manually test.
- Tests should function as documentation. If the test doesn't document anything
  and isn't likely to catch a regression, it's probably not worth it.
