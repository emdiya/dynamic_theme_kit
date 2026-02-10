# Dynamic Theme Kit

Dynamic Theme Kit is a runtime theming asset repository for Flutter apps.
It lets apps download and switch complete UI theme packs (colors, icons, and images) without shipping a new app build.

## Quick start

1. Run MinIO locally (Docker).
2. Create a public bucket and upload `themes/`.
3. Point your app to `http://localhost:9000/theme-assets/themes/index.json`.
4. Load a theme and verify `pack.json` + assets are reachable.

Quick `mc` commands (public read):

```bash
mc anonymous set download myminio/dynamic-theme-kit
mc anonymous get myminio/dynamic-theme-kit
```

## Demo app guide (`flutter-dynamic-theme-kit`)

Demo repository:

- `https://github.com/emdiya/flutter-dynamic-theme-kit.git`

1. Clone and run demo app:

```bash
git clone https://github.com/emdiya/flutter-dynamic-theme-kit.git
cd flutter-dynamic-theme-kit
flutter pub get
flutter run
```

2. Configure theme index URL in the demo app to your MinIO bucket path.

Use one of these:

- `http://localhost:9000/dynamic-theme-kit/themes/index.json`
- `http://localhost:9000/theme-assets/themes/index.json`

3. If running Android emulator, replace `localhost` with `10.0.2.2`.

Example:

- `http://10.0.2.2:9000/dynamic-theme-kit/themes/index.json`

## Run MinIO locally (Docker)

```bash
docker run -d \
  --name minio \
  -p 9000:9000 \
  -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin123 \
  quay.io/minio/minio server /data --console-address ":9001"
```

Open MinIO console:

- `http://localhost:9001`
- user: `minioadmin`
- pass: `minioadmin123`

MinIO API endpoint:

- `http://localhost:9000`

## Create bucket + set public read (console way)

1. Go to `http://localhost:9001`.
2. Buckets -> Create Bucket.
3. Name: `theme-assets`.
4. Open bucket -> Anonymous / Access Policy.
5. Set policy to Public or paste this read-only policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::theme-assets/*"]
    }
  ]
}
```

Alternative MinIO UI flow (for bucket `dynamic-theme-kit`):

1. Click your bucket from the left sidebar: `dynamic-theme-kit`.
2. Open Bucket Settings / Access Policy from the top-right:
   - click the `Settings` icon, or
   - click the three-dots menu.
3. Change access to public (download only):
   - Access Policy: `Public`, or
   - Anonymous Access: `Download`.
4. Click Save / Apply.
5. Confirm bucket access changed from `PRIVATE` to `PUBLIC` or `DOWNLOAD`.

Test in browser (important):

- `http://localhost:9000/dynamic-theme-kit/themes/water_festival_2026/backgrounds/background.png`
- If the image loads, public read access is working.

## MinIO CLI (`mc`) setup and public access

With these credentials, you can configure `mc` and make your bucket public (download-only).

1. Set MinIO alias (Mac terminal).

If MinIO is running on your machine:

```bash
mc alias set myminio http://localhost:9000 minioadmin minioadmin123
```

If MinIO is on another server (replace `SERVER_IP`):

```bash
mc alias set myminio http://SERVER_IP:9000 minioadmin minioadmin123
```

Verify:

```bash
mc alias ls
```

2. Turn on public access (read/download only).

Bucket name example: `dynamic-theme-kit`

```bash
mc anonymous set download myminio/dynamic-theme-kit
```

Verify:

```bash
mc anonymous get myminio/dynamic-theme-kit
```

Expected output includes:

```text
Access: download
```

3. Test in browser.

```text
http://localhost:9000/dynamic-theme-kit/themes/water_festival_2026/backgrounds/background.png
```

If it opens, public access works.

## Upload your `themes/` folder into MinIO

Console upload (easy):

1. Open bucket `theme-assets`.
2. Create a folder named `themes`.
3. Upload the entire local `themes/` folder contents into the MinIO `themes/` folder.

Your bucket should look like:

```text
theme-assets/
└── themes/
    ├── index.json
    ├── khmer_new_year_2026/...
    └── water_festival_2026/...
```

## What is in this repository

This repo currently stores theme pack files and metadata that can be hosted on static storage (MinIO, S3, CDN, or NGINX).

```text
dynamic_theme_kit/
├── themes/
│   ├── index.json
│   ├── khmer_new_year_2026/
│   │   ├── pack.json
│   │   └── preview.png
│   └── water_festival_2026/
│       ├── pack.json
│       └── preview.png
├── README.md
├── MINIO_SETUP.md
└── LICENSE
```

## How theme loading works

1. App fetches `themes/index.json`.
2. User picks a theme from the list.
3. App fetches `<theme_id>/pack.json`.
4. App resolves relative asset paths from the theme folder.
5. App caches files locally and applies the theme.

Example hosted URL pattern:

- `https://<host>/themes/index.json`
- `https://<host>/themes/khmer_new_year_2026/pack.json`
- `https://<host>/themes/khmer_new_year_2026/preview.png`

## Theme index format

`themes/index.json` is an array of available themes:

```json
[
  {
    "id": "khmer_chinese_new_year_2026",
    "name": "Khmer Chinese New Year 2026",
    "version": 1,
    "preview": "khmer_chinese_new_year_2026/backgrounds/preview.png"
  },
  {
    "id": "khmer_new_year_2026",
    "name": "Khmer New Year 2026",
    "version": 1,
    "preview": "khmer_new_year_2026/backgrounds/preview.png"
  },
  {
    "id": "pchum_ben_day",
    "name": "Pchum Ben Day",
    "version": 1,
    "preview": "pchum_ben_day/backgrounds/preview.png"
  },
  {
    "id": "tukata_khmer_cartoon",
    "name": "Tukata Khmer Cartoon",
    "version": 1,
    "preview": "tukata_khmer_cartoon/backgrounds/preview.png"
  },
  {
    "id": "water_festival_2026",
    "name": "Water Festival 2026",
    "version": 1,
    "preview": "water_festival_2026/backgrounds/preview.png"
  }
]
```

Field notes:

- `id`: unique folder-safe identifier.
- `name`: display name for users.
- `version`: increment when pack content changes.
- `preview`: relative path from the `themes/` root (for current packs: `<theme_id>/backgrounds/preview.png`).

## Theme pack format

Each theme folder contains `pack.json` plus referenced assets.

Example (`themes/<theme_id>/pack.json`):

```json
{
  "id": "khmer_new_year_2026",
  "name": "Khmer New Year 2026",
  "version": 1,
  "colors": {
    "primary": "#D61C4E",
    "background": "#FFFFFF",
    "textPrimary": "#111827"
  },
  "assets": {
    "homeBackground": "backgrounds/background.png",
    "preview": "backgrounds/preview.png",
    "thumbnail": "backgrounds/thumbnail.png"
  },
  "icons": {
    "angkor": "icons/angkor_master.png",
    "lotus": "icons/lotus_master.png",
    "water": "icons/water_master.png"
  }
}
```

Conventions:

- `id` in `pack.json` should match the folder name and index entry.
- All asset/icon paths are relative to the theme folder.
- Keep icon keys stable so app mapping does not break.
- Recommended assets in this repo are `homeBackground`, `preview`, and `thumbnail`.

## Add a new theme

1. Create `themes/<new_theme_id>/`.
2. Add `pack.json`, `preview.png`, and all referenced assets.
3. Add a new object to `themes/index.json`.
4. Keep `id` and `version` consistent between index and pack.
5. Validate all file paths before upload.

Quick local checks:

```bash
# Validate JSON files
jq . themes/index.json
jq . themes/<new_theme_id>/pack.json

# Ensure index references a valid theme folder
ls themes/<new_theme_id>
```

## MinIO hosting

Optional detailed reference:

- `MINIO_SETUP.md`

Recommended public bucket layout:

```text
theme-assets/
└── themes/
    ├── index.json
    ├── khmer_new_year_2026/...
    └── water_festival_2026/...
```

## Content type recommendations

Set correct MIME types in your object storage or CDN:

- `.json` -> `application/json`
- `.png` -> `image/png`
- `.webp` -> `image/webp`

## Troubleshooting

- Theme not shown in app:
  - Confirm theme object exists in `themes/index.json`.
- Assets fail to load:
  - Check paths in `pack.json` are correct and case-sensitive.
- Updates not appearing:
  - Increase `version` and invalidate CDN cache if used.
- 403 or inaccessible files:
  - Re-check bucket public-read policy.
