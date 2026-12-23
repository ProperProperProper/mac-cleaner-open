# Contributing

Keep changes focused and document behavior accurately. Do not commit credentials, personal data, generated packages, signing keys, or customer configuration.

Before proposing a change, inspect its effects and validate it using the development guidance in the README. For operating-system scripts, test on a disposable machine or virtual machine before using production devices. Include a concise description of the change and the validation performed.

For Rust changes, run `cargo test --release` and `cargo clippy --all-targets -- -D warnings` on macOS where possible. Some integration behavior depends on macOS tools and permissions.
