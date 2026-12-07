# Lessons waiting for something

Finished drafts that are not live yet go here (see CLAUDE.md, "Pending lessons").

## Voice to redo with Zyphra (MyFairyVoice)

From 28 Nov 2026 Zyphra's speech endpoint answered `model_not_found` for every model while
the rest of the API worked (an outage on their side). These lessons were published on
29 Nov with the OpenAI `cedar` voice instead, and should get MyFairyVoice once Zyphra works:

- `kalikantzaros` (clips 0–9)
- `xristougenniatiko-karavaki` (clips 0–8)
- `xristougenniatiko-dentro` (clips 0–9)
- `melomakarona` (clips 0–8)
- `salingari` (clips 0–8, added 1 Dec with cedar)
- `ouranio-toxo` (clips 0–8, added 1 Dec with cedar)
- `diastimoploio` (clips 0–7, added 4 Dec with cedar)
- `elkithro` (clips 0–7, added 4 Dec with cedar)
- `agios-vasilis` (clips 0–9, added 4 Dec with cedar)
- `mpiskotoulis` (clips 0–7, added 4 Dec with cedar)
- `zaxaroto` (clips 0–7, added 4 Dec with cedar)
- `angelos` (clips 0–8, added 6 Dec with cedar)
- `xionanthropos` (clips 0–8, added 6 Dec with cedar)
- `deinosavros` (clips 0–7, added 6 Dec with cedar)
- `pigkouinos` (clips 0–7, added 6 Dec with cedar)
- `pterodaktylos` (clips 0–7, added 2026-12-06 with cedar)
- `treno` (clips 0–7, added 2026-12-06 with cedar)
- `salingari-fyllo` (clips 0–7, added 2026-12-06 with cedar)
- `paliatsos` (clips 0–8, added 2026-12-06 with cedar)
- `tyrannosavros` (clips 0–7, added 2026-12-07 with cedar)
- `tyrannosavros-parti` (clips 0–8, added 2026-12-07 with cedar)
- `super-tyrannosavros` (clips 0–8, added 2026-12-07 with cedar)

Re-voice them through publish, which trims, checks and retries failing clips (3 tries):

```bash
for id in kalikantzaros xristougenniatiko-karavaki xristougenniatiko-dentro melomakarona salingari ouranio-toxo diastimoploio elkithro agios-vasilis mpiskotoulis zaxaroto angelos xionanthropos deinosavros pigkouinos pterodaktylos treno salingari-fyllo paliatsos tyrannosavros tyrannosavros-parti super-tyrannosavros; do
  node -e 'const {LESSONS}=require("./public/lessons.js");const l=LESSONS.find(x=>x.id===process.argv[1]);require("fs").writeFileSync("drafts/"+l.id+".json",JSON.stringify(l,null,2))' $id
  node scripts/new-lesson.js publish drafts/$id.json
done
```

Delete this section when done.
