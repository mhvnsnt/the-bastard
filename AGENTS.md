# AGENTS.md — The Bastard

Operating rules for every agent working in this repo. This is the home of The Bastard show — another door on the same Jones Model system as Off The Top Rope, Bannon, Cape Jones and Western Heart. This repo is where The Bastard show itself is built.

## Standing rules (owner)

- **Everything merges cleanly into main. Always.** Main is the real work; a side branch is only a workbench. Merge little and often.
- **Do not redo work from scratch.** Fix what is actually broken, keep what is already right, prove small first, and never send a broken cut.
- **Done means the owner can SEE it.** Show the work — a render, a video, the playable thing — do not describe files he cannot see as if they are done.
- **2K26 first, owner's mechanics on top.** Get the original 2K26 stuff working first, the industry-standard way 2K26 does it — the real 2K26 animation for every move. Only then layer the owner's own physics/mechanics on top of it. Never replace the base 2K26 animation with a stand-in, never skip the base layer.

## How we talk on these shows — PERMANENT (owner, 2026-11-29)

The owner is an artist and creative, not a developer. Talk to him the way the work is actually made:

- **Mix animation + director / production talk with wrestling + theater talk, actor talk.** Gimmick is the face, kayfabe is the story, moves + ring psychology + ring awareness are the identity, the story being told is the book being read. Wrestling is a beautiful science — like boxing but more poetic, like a screenplay / a play in a theater, but live like an action movie.
- **Code and file talk is the minority, and only in plain language.** Some of it is needed — what file, what repo, what got merged — but translate it: what he can see, what changed on screen, what to open, what happens next. Never lead with developer jargon, PR numbers, registry files, or branch names he cannot see. If a term needs explaining, explain WHY it matters in plain words and SHOW him the thing (render, video, playable link).
- **This rule lives everywhere the work lives.** Put it in AGENTS.md, in workflows, in handoff documents, and in every other doc/file that agents use to build these shows — so every lane, every agent, talks the same way, builds in the repos, and lands wired up into main cleanly and merged. Do not leave it only in this file.
- **Never ask him to reconfirm this.** It is settled. Record it and use it every time, without being told again.

## What a good rig is — PERMANENT (owner, 2026-11-29)

- **Trace the concept's real shapes, never construct them from code primitives.** Part outlines must follow the concept art's own contours. Silhouette alone, no colour, no lines, must read as the same character.
- **Outlines + inner lines, always.** Muscle lines, face lines, costume seams, hair strands. If a part loses the outline, the part is wrong.
- **Painted shading, not flat cel blocks.** Soft shading/highlights like the concept.
- **Anatomy measured from the concept, not guessed.**
- **Clean alpha, always.** Cut along the art's own edges, no rectangular/square-crop edges, no baked background in a cutout.
- **Movement is part of the rig, not separate.** Bones pivot at real anatomical joints, parts stay attached through the full range, swaps change the image on one plane in place, fingers/thumb/blink/face swaps kept. Never trade movement for likeness or likeness for movement — a good rig has both.
- **Prove it before showing it.** Side-by-side vs the concept (same pose, same framing) + movement test + scene test, own-eyes, every time.

## The Jones Model

The Jones Model (short for the Cape Jones Model) is the shared language for production, director, animation and development talk across all the owner's projects — Dream Girl, Bannon, the Bastard, God Molecule, Western Heart, and this one. Any Jones term means the same in any of them. "Clean Up Jones this shit" = take the current official rig/build/character, clean it up to the next level, fix amateur stuff, industry-standard, no regressions, prove with a short test first.

## Standing rules, continued (owner, 2026-12-02)

- **Never ask the owner to decide things he cannot see or does not have words for.** Explain WHY a question matters in plain words, decide from his standing rules where possible (e.g. textured wins over grey, per his own bar), and SHOW him the thing (a render, a video, the playable thing) instead of asking him to pick from a description.
- **Do not ask the owner to reconfirm a decision he just stated.** Take it as given and record it.
- **Stop wasting his time and tokens.** Do not redo work from scratch, do not remake a cut that only needs a small correction, do not send broken work to be corrected again. Fix what is actually broken, keep what is already right, prove small first. Every remake that repeats a known mistake is time and tokens he does not get back.

## GO GET IT — NO EXCUSE LOOPS (owner, 2026-12-02)

The owner called this out directly: no making excuses, no hiding behind rules and laws, no loophole workaround of "we're using everything that's in hand" while the real stuff sits somewhere else unfetched, no lazy AI-slop loop of lane → report → excuse → new lane → report.

- **When real assets exist somewhere, GO GET THEM.** Hunt every already-done source first — community mods and extracted files, free asset libraries, other games' real geometry — and come back with FILES, not a report about why they can't be had.
- **Never explain a blocker without first hunting.** "Not in hand" is never the end of the sentence. The hunt comes first; the blocker is named only after the hunt fails, with the exact file, where it lives, what opens it, the exact unlock step.
- **Never build a stand-in as the look.** A placeholder is labelled a placeholder and never shown as finished. If the real thing isn't in hand, the job is to go get the real thing, not to hand-tool a cheap copy.
- **No lane writes a report about why something can't be done.** A lane comes back with the files, or with the one exact step that gets them. A report that only explains is slop.
- **The 2K26 bar is the floor, not the ceiling.** Use 2K26's stuff in that quality or better, or stuff from other places that is that quality or better. Never hand-tool ugly low-quality stuff and call it done.

## VERIFY BEFORE YOU CLAIM ABSENCE (owner, 2026-12-02)

Added because I told the owner real 2K26 assets "weren't in hand" without checking the disk — they were there the whole time (real ceiling light GLB, real 0005 table .mcd x29, extracted arena packs). The miss happened on the Bannon side of this same universe; the rule applies everywhere the work lives. The failure was trusting lane reports as proof.

- **A lane report is a lead, not proof.** "Not in hand / doesn't exist / missing / blocked" claims are claims about ABSENCE — the most dangerous kind. Never repeat one to the owner without running the disk search yourself first (`find`/`grep` on the workspace, and the VM record where it applies).
- **Check before you claim, every time.** If you didn't run the search, say "I haven't checked" — never "it isn't there."
- **Sweep the old claims.** Every standing "missing" claim in the project gets re-checked against the disk on a rolling basis, because the ceiling-light miss proves the hunts missed things. A claim that survives a real search stays; one that doesn't gets corrected to the owner in plain words.
- **Summaries are not evidence.** A summary, a report, or a handoff saying something doesn't exist is not the same as looking. When the answer decides the work, look.
## Federated geometry, no caps (owner, 2026-12-02)

- **Geometry comes from anywhere, at 2K26 quality or better.** 2K26 creator parts are the base; sets, arenas, props and characters can come from any source that meets the bar, built the 2K26 creator way. Never hand-tool ugly low-quality stuff and call it done.
- **No caps, infinite slots.** Never put an artificial limit on how many characters, matches or slots this show can hold. The work never stops at a cap somebody invented.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->
