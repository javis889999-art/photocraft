# Photocam by VH

Photocam by VH is a community fork of PhotoCraft. It retains the upstream editor engine and uses the upstream MIT OR Apache-2.0 licensing terms. This fork adds a branded browser entry screen and a GitHub Actions workflow that packages the browser build for static hosting such as Cloudflare Pages.

## Build

Run the **Photocam Web Build** workflow from GitHub Actions, or push a change to a watched web source path on `main` or `photocam-branding-khmer`. The workflow creates the `photocam-by-vh-cloudflare-pages` artifact. Download and extract the ZIP, then upload the contents of its `photocraft-web-*` directory to Cloudflare Pages using Direct Upload.

## Khmer fonts

The web workflow stages Noto Sans Khmer Regular with its SIL Open Font License and SHA-256 manifest entry. Fonts are served as static assets and loaded on demand by the browser app.

## Current status

The initial branding and packaging workflow are committed on the `photocam-branding-khmer` branch. The first CI build must pass before the package should be considered deployable. PhotoCraft is an early-alpha editor; this fork does not claim feature parity with Photoshop.
