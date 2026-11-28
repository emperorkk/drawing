# Lessons waiting to be published

These drafts are finished and checked (`node scripts/new-lesson.js check`), but their voice
clips are missing: on 28 Nov 2026 Zyphra returned `model_not_found` for every model
(`ZONOS3-Mini` and `ZONOS2`) while the API key itself still worked, so the account most likely
lost access (credit or plan).

| Draft | Steps | Step sheet |
|---|---|---|
| `kalikantzaros.json` | 9 | `kalikantzaros.png` |
| `xristougenniatiko-karavaki.json` | 8 | `xristougenniatiko-karavaki.png` |
| `xristougenniatiko-dentro.json` | 9 | `xristougenniatiko-dentro.png` |
| `melomakarona.json` | 8 | `melomakarona.png` |

When Zyphra works again, publish each one (this adds it to `lessons.js`, voices it, builds
the pages and validates), then delete it from this folder:

```bash
node scripts/new-lesson.js publish pending/<id>.json
```
