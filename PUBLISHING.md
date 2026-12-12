# Publishing Guide - winrt-xaml v0.3.0

This guide covers the steps to publish `winrt-xaml` and `winrt-xaml-macros` to crates.io.

## Pre-Publication Checklist

### ✅ Completed
- [x] Version bumped to 0.3.0 in all Cargo.toml files
- [x] CHANGELOG.md created with complete release notes
- [x] LICENSE-MIT and LICENSE-APACHE added
- [x] Package metadata updated (description, repository, keywords, etc.)
- [x] All examples working and tested
- [x] All tests passing (144 tests)
- [x] All clippy warnings fixed
- [x] Documentation complete and up-to-date
- [x] README.md updated
- [x] Release branch created
- [x] Main branch created and tagged (v0.3.0)

### 📋 Pre-Publish Verification

Before publishing, verify the following:

```bash
# 1. Clean build succeeds
cargo clean
cargo build --release --features xaml-islands

# 2. All tests pass
cargo test --features xaml-islands

# 3. All examples compile
cargo build --examples --features xaml-islands

# 4. Documentation builds
cargo doc --no-deps --features xaml-islands

# 5. Package can be created
cargo package --allow-dirty
```

## Publishing Steps

### Steps 1-4: Push the tag; CI publishes

Publishing is done by `.github/workflows/release.yml` with crates.io Trusted
Publishing (OIDC): no crates.io token is needed locally or stored in CI. After
the release branch is merged into `main`, tag the merge commit and push the tag:

```bash
git checkout main && git pull
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

The workflow runs on Windows in the `crates-io` environment. It refuses a tag
that does not match `winrt-xaml`'s version in `Cargo.toml` or is not on `main`,
then publishes every crate whose version is not on crates.io yet:
`winrt-xaml-macros` first, then `winrt-xaml`. A re-run skips what is already
published.

Keep the `winrt-xaml-macros` dependency in `Cargo.toml` as
`{ version = "...", path = "winrt-xaml-macros" }`: crates.io uses the version,
local builds use the path. When `winrt-xaml-macros` gets a new version,
update that dependency version too.

### Step 5: Create GitHub Release

Go to: https://github.com/pegasusheavy/winrt-xaml/releases/new

**Tag**: v0.3.0
**Title**: Release v0.3.0 - Reactive Data Binding & Enhanced Controls

**Description**: (Copy from CHANGELOG.md or use the PR body)

```markdown
## Release v0.3.0

Production-ready Rust library for creating modern Windows UIs using WinRT and XAML with reactive data binding.

### 🎯 Major Features

#### Reactive Data Binding System
- **Property<T>**: Observable values with subscriber notifications
- **ObservableCollection<T>**: Reactive collections with change tracking
- **Computed<T>**: Derived values that automatically update
- Thread-safe reactive primitives using Arc<Mutex<_>>

#### New Controls
- CheckBox, ComboBox, Slider, ProgressBar, RadioButton

#### Compile-Time XAML
- `xaml!` procedural macro for zero-overhead XAML parsing
- Compile-time error checking
- Serde-compliant deserialization

### 📊 Performance
- Property operations: 30-80ns
- Notifications (10 subscribers): <1µs
- 144 unit tests, 75-100% coverage

### 📦 Installation

```toml
[dependencies]
winrt-xaml = { version = "0.3.0", features = ["xaml-islands"] }
```

See [CHANGELOG.md](CHANGELOG.md) for complete details.
```

**Assets**: The GitHub action will automatically attach the source code archives.

### Step 6: Announce the Release

Consider announcing on:
- Reddit: /r/rust
- Twitter/X: #rustlang
- This Week in Rust newsletter
- Rust Users forum

### Step 7: Update Documentation Site

If you have a docs site (e.g., docs.rs or custom), ensure it's updated:

```bash
# docs.rs will automatically build documentation
# Verify at: https://docs.rs/winrt-xaml/0.3.0/
```

## Post-Publication Checklist

- [ ] Verify crate appears on crates.io: https://crates.io/crates/winrt-xaml
- [ ] Verify documentation on docs.rs: https://docs.rs/winrt-xaml
- [ ] Test installation in a fresh project
- [ ] Update GitHub repository settings to use `main` as default branch
- [ ] Create announcement blog post/tweet
- [ ] Monitor for issues/feedback

## Troubleshooting

### "crate not found" errors

If users report they can't find the crate immediately after publishing, it may take a few minutes for crates.io to index it. Ask them to wait 2-3 minutes and try again.

### Missing files in published crate

Ensure your `.gitignore` doesn't exclude necessary files. Check with:

```bash
cargo package --list
```

### Documentation build failures on docs.rs

Check the docs.rs build log. Common issues:
- Missing feature flags
- Platform-specific dependencies
- Network access during build (not allowed)

For Windows-specific crates, add this to `Cargo.toml`:

```toml
[package.metadata.docs.rs]
default-target = "x86_64-pc-windows-msvc"
targets = ["x86_64-pc-windows-msvc"]
features = ["xaml-islands"]
```

## Version Bumping for Future Releases

For the next release:

```bash
# Update version in Cargo.toml files
# Update CHANGELOG.md
# Create release branch
git checkout -b release/v0.4.0
git push -u origin release/v0.4.0
# Create PR to main
# After merge:
git checkout main
git tag -a v0.4.0 -m "Release v0.4.0"
git push origin v0.4.0
# The tag push publishes to crates.io (see Steps 1-4)
```

## Support

- GitHub Issues: https://github.com/pegasusheavy/winrt-xaml/issues
- Discussions: https://github.com/pegasusheavy/winrt-xaml/discussions
- Email: [Your support email]

## License

This project is licensed under MIT OR Apache-2.0.
