# Dynamic Theme Kit

Dynamic Theme Kit is a Flutter theming system that lets you install, cache, and switch full UI theme packs at runtime.

Theme packs are hosted on static hosting. In production, this repo is designed to use **MinIO** as primary storage for theme assets, exposed via public HTTP URLs (optionally behind NGINX/CDN).

## Repository Layout

```text
dynamic_theme_kit/
├── themes/                 # Theme store + packs (upload to MinIO)
├── apps/                   # Optional demo app
├── packages/dynamic_theme_kit/  # Future Flutter package
├── README.md
├── MINIO_SETUP.md
└── LICENSE