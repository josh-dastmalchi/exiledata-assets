---
description: "From 1.0.0 (2026-12-07) GGG posts PoE2 patch notes on pathofexile2.com/community; the forum thread is a pointer. BUILT + pushed 2026-12-08 (ext 34841bd): patchnotes.ts reads both sources; `--refetch-posts` re-reads GGG's edits"
type: reference
updated: 2026-12-11
---

# Patch notes moved to poe2 site

From **1.0.0 (2026-12-07)** GGG posts PoE2 patch notes on `https://pathofexile2.com/community/post/<id>` (1.0.0 = post 683). The forum thread (4023062) is only a pointer.

**BUILT 2026-12-08, not yet committed/pushed** (update 2026-12-11: committed + pushed as ext `34841bd`) (extraction `dat-export/patchnotes-community.ts` + changes to patchnotes.ts / patch-status.ts; data synced to exiledata-ui). Community releases are keyed `threadId: "post-<id>"` with `forumThreadId` = the pointer thread, which is dropped from the forum side.

API traps (non-obvious): listing is `/internal-api/community/posts?tags[]=patch-notes&sort=new&offset=N`; `tags` MUST be an array (`tag=` is silently ignored and returns the whole feed); paging is by item `offset`. Players post copy-pasted "Content Update 1.0.0" titles, so filter on `type === 'patch_notes'` + `author.staff`, never title. Body is ProseMirror JSON. GGG edits posts in place (1.0.0 got an "Updates for 8th December" spoiler), and bodies are archived, so re-ingest edits with `npm run notes -- --refetch`. Update 2026-12-11: prefer `npm run notes -- --refetch-posts` (ext `a550925`), which re-reads only the pathofexile2.com posts; `--refetch` also re-downloads all ~270 forum threads (`patchnotes.ts` header).

GGG labels each in-place revision with a PLAIN paragraph ("Updates for 11/12/26 (NZT)") followed by a spoiler; since ext `dd834ae` the parser makes that label a heading one below the last real heading, with the spoiler's bold section labels nested under it (before, every revision after the first merged into the previous block's last bug-fix list). 1.0.0 has three such blocks (8th Dec, 10/12, 11/12).

Related: [patch-notes-feature](patch-notes-feature.md), [poe2-1-0-launch-prep](poe2-1-0-launch-prep.md).
