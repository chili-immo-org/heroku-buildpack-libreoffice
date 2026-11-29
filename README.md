# heroku-buildpack-libreoffice

> **chili-immo fork.** Upstream downloads the AppImage from `appimages.libreitalia.org` in a single attempt, so every build without a cached tree failed while that host's TLS certificate was expired (chili-immo-org/chili-immo#6991). This fork installs the same LibreOffice tree, built from the official TDF deb archive (`downloadarchive.documentfoundation.org`) with retries and SHA-256 checks, falls back to the upstream AppImage, and publishes a tree only when its content digest matches `LIBREOFFICE_TREE_SHA256`. The apt dependencies and the runtime environment are unchanged. Deployments pin a commit of this repository; never rewrite its history.

A Heroku buildpack that installs LibreOffice for document conversion (e.g. DOCX to PDF) on the heroku-24 stack.

This is a single buildpack that replaces the need for both [heroku-buildpack-apt](https://github.com/heroku/heroku-buildpack-apt) and a separate LibreOffice buildpack. It installs LibreOffice via AppImage and its required X11 system dependencies via apt, all in one step.

## Why?

The standard apt buildpack approach (`libreoffice-writer` or `libreoffice-writer-nogui`) is broken on heroku-24 due to missing shared libraries and broken UNO configuration paths. The AppImage approach works reliably.

This buildpack also:

- **Pins a specific LibreOffice version** rather than pulling "latest"
- **Verifies downloads with SHA-256** to prevent dependency chain abuse
- **Produces clean build logs** instead of dumping apt-get output

## Usage

Add the buildpack to your Heroku app, before your language buildpack (e.g. Ruby, Node):

```bash
heroku buildpacks:add --index 1 https://github.com/velocity-labs/heroku-buildpack-libreoffice -a your-app
```

No `Aptfile` or configuration is needed. Just deploy.

At runtime, `soffice` is on your PATH:

```bash
soffice --headless --convert-to pdf document.docx
```

## Build Output

Cached builds:

```
-----> Using cached LibreOffice 26.2.2.2
       Installing to vendor/libreoffice
-----> Installing 9 system dependencies
       * libsm6 (2:1.2.3-1build3)
       * libice6 (2:1.0.10-1build3)
       ...
-----> LibreOffice buildpack complete (libreoffice26.2)
```

## Updating LibreOffice

A new version needs every pin at the top of `bin/compile` updated together: `LIBREOFFICE_VERSION`, the SHA-256 of the deb archive (`LIBREOFFICE_DEB_SHA256`), of the en-GB langpack (`LIBREOFFICE_LANGPACK_SHA256`) and of the AppImage (`LIBREOFFICE_SHA256`), and the tree digest (`LIBREOFFICE_TREE_SHA256`). chili-immo pins the same values in `scripts/build-scalingo-container.sh`; follow its runbook `docs/runbooks/scalingo-build-parity.md`:

1. Download the three files from the URLs in `bin/compile` and take each SHA-256 (`sha256sum <file>`).
2. Compute the tree digest: extract the AppImage (`./LibreOffice.AppImage --appimage-extract`), keep only `squashfs-root/opt` and `squashfs-root/usr`, move what remains to `<dir>/libreoffice-<version>/extracted` and run chili-immo's `scripts/scalingo-libreoffice-cache.sh digest <dir> <version> - - - x86_64`. Build the deb tree the way `from_debs` in `bin/compile` does and check that it gives the same digest.
3. Update the pins here and in chili-immo, commit here, and pin the new commit in chili-immo's `.buildpacks`.

The new version lives in a new cache directory (`libreoffice-<version>`), so no cache purge is needed; the build removes the trees of other versions.

## How It Works

1. Without a cached tree, builds the LibreOffice tree from the official TDF deb archive (falls back to the AppImage), downloading with retries and verifying each file's SHA-256
2. Publishes the tree to the build cache only when its content digest matches `LIBREOFFICE_TREE_SHA256` (fails the build otherwise)
3. Copies the tree to `vendor/libreoffice/`
4. Installs X11 shared libraries (libsm6, libice6, etc.) via apt
5. Writes a `.profile.d` script to configure PATH and LD_LIBRARY_PATH at runtime

The extracted tree is cached between builds.

## License

MIT
