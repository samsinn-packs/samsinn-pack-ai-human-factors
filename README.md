# samsinn-pack-ai-human-factors

A samsinn pack that surfaces the **AI Human Factors Wiki** — a
technical primer on AI systems for Human Factors and Safety specialists.

This pack is **thin metadata**. The wiki content lives at
[samsinn-wikis/ai-human-factors-wiki](https://github.com/samsinn-wikis/ai-human-factors-wiki)
and renders at https://samsinn-wikis.github.io/ai-human-factors-wiki/.
samsinn links to it; it does not download or cache pages.

## Install

In a running samsinn instance:

```
install_pack samsinn-packs/samsinn-pack-ai-human-factors
```

Then activate the pack in any room where the link should appear
(Settings → Packs → toggle `ai-human-factors` for the room).

## What's in the manifest

```json
{
  "name": "ai-human-factors",
  "wikis": [
    { "name": "AI Human Factors Wiki", "url": "https://samsinn-wikis.github.io/ai-human-factors-wiki/" }
  ]
}
```

## History

Originally bundled wiki content was published in this repo. Replaced
with thin metadata in v0.2.0 (samsinn commit N) — content stays in
its source repo where it can be viewed + edited normally.
