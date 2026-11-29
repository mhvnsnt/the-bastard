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
