This page exists to help maintainers with project specific tasks.

Creating and publishing a release
---------------------------------

1. Check out `main` and `git pull` all remote changes.
2. Update the version number in `Cargo.toml` and commit the change.
3. Push the change to remote `main`.
4. For the commit that was just added, create a new tag whose name is the version found in `Cargo.toml`.
5. Push the tags to GitHub.

The `release` workflow will detect the new tag, publish the crate to Crates.io, build release for each supported platform, and create a new Release page. Once the new Release page has been created, use [this release](https://github.com/kherge/rs.aws-login/releases/tag/1.0.1) as a reference on how to document new ones.

Managing Signing Certificates
-----------------------------

### macOS Builds

The certificate expires on **January 3, 2027** and will need to be replaced.