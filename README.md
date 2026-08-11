# ziploader

Tiny PHP tool: paste a ZIP URL → server downloads it → extracts it into a folder.

## Setup

1. Drop the folder into a web-accessible path (e.g. an aaPanel site root).
2. Set a strong token — either edit `$TOKEN` in `index.php` or set the env var:
   ```
   export ZIPLOADER_TOKEN='some-long-random-string'
   ```
3. (Optional) Change `$BASE_DIR` to where extracted content should land.
4. Open in browser:
   ```
   https://your-domain/ziploader/?token=YOUR_TOKEN
   ```

## Notes

- 500 MB download cap by default (`$MAX_BYTES`).
- Requires PHP `curl` and `zip` extensions (both standard on aaPanel PHP).
- Folder name is sanitized to `[A-Za-z0-9_-]` only.
- Put it behind a location block with IP allow-list if you're paranoid.
