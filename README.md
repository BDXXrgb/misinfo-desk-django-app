# misinfo-desk-django-app

**Version 0.1.0** | Early. It does what is described here and little else.

A page for checking political images that may be fake or recycled.

### In this version

- Django template tags with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Class-based view example
- Admin-editable referral code
- Wagtail block

### Run

- [ ] Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- [ ] Set `FACESEEK_REF = "YOURCODE"` in settings.
- [ ] `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
