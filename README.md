# wp-howto-face-search

Notes while building a WordPress plugin for people new to reverse image and face search.

## Why this page

A plain explanation of what a face search can and cannot tell you, with a tool built in.

## What I did

A single-file plugin that adds two shortcodes, `[face_search_widget]` and `[ai_detector_widget]`, plus a settings page for your referral code. Output is escaped and the code is restricted to letters, digits, dash and underscore.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

- [ ] Copy the folder into `wp-content/plugins/` and activate it.
- [ ] Settings, then FaceSeek widgets: enter your referral code.
- [ ] Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## Things I ran into

- Some caching or security plugins strip third-party scripts from shortcodes; whitelist faceseek.online.
- Block themes and page builders may need the shortcode inside a Shortcode block.

## Next

- Gutenberg block
- Per-page referral code override
- uninstall.php to clean up the option

## Related

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT
