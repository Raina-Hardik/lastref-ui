# Contributing

Thanks for helping out. Bug reports, fixes and new features are welcome.

## Before you start

For anything bigger than a small fix, open an issue first so we can agree on
the approach.

## Setup

lastref targets Linux only. We support both glibc and musl (including Alpine)
on x86_64 and aarch64.

You need a recent stable Rust toolchain; [rustup](https://rustup.rs) is the
easiest way to get one. CI builds and tests every supported target.

## Checks

CI runs:

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace --all-targets`

Run the same checks locally before opening a PR.

## Pull requests

- One change per PR, with tests where it makes sense.
- Every PR must reference the issue it closes in the description, e.g.
  `Closes #123`.
- PR titles follow `verb(scope): desc`, e.g.
  `fix(scanner): handle empty extent`. The PR title becomes the squash-merge
  commit message, so keep it accurate.
- Commit messages inside the PR can be whatever you like; they are squashed.
- Keep the description short: what changed and why.

## AI-assisted contributions

You're welcome to use AI tools. If you do:

- tick the AI box in the PR template, and
- end the PR title with `[AI:<model>]`, e.g.
  `fix(scanner): handle empty extent [AI:claude-opus-4-6]`.

The checkbox and the `[AI:<model>]` title suffix must match: both or neither.
Use the model's short slug in the tag.

You are responsible for every line you submit: understand it, test it, and
be ready to explain it.

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your work is licensed under either of
[MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
