# Reddit post — final draft

**Target subreddit**: r/2b2t

**Title**:

> I spent months figuring out why 2b2t lavacasts looked "unfinished" between 2017–2019 — here's the plugin combination that caused it

**Body**:

> If you've seen 2b2t renders from the 2017–2019 era, you've seen the signature "unfinished" lavacast look: clean solidified crests, incomplete jagged walls, stray floating blocks, water with holes that never refill, and in the extreme — lava literally frozen in midair (there's a FitMC clip where he had to relog to thaw his own lava while building a cast).
>
> For years the only explanation I ever heard was a vague "physics bug." Nobody has publicly shown how to reproduce it. I spent months reverse-engineering what Hausemaster's plugin stack must have been doing to produce those artifacts. This is the write-up.
>
> **TL;DR**: it's not a single bug. It's the predictable visual output of three things running simultaneously: Cyberpwn's **React** (a 2017 anti-lag plugin) with `freeze-all-liquid-on-lag: true`, Paper's **`fastDrainLava`** world-setting, and a server permanently sitting below React's low-TPS threshold. I built a small plugin suite that reproduces the look on a private Paper 1.12.2 server. Repo: https://github.com/alexiris2010-gif/old-2b2t-recreation-suite
>
> About React and distribution: the React version I used historically (4.2.7, 2017) was under Cyberpwn's old proprietary EULA so that specific binary stays off GitHub. But the project has since relicensed — VolmitSoftware's React on GitHub is **GPL-3.0** now, which means community forks (including an Apollo port) are perfectly fine as long as they stay GPL-3.0. The repo documents the Apollo layer as a technical spec so anyone can port it; the two other plugins I wrote (TpsHold and Lava2016 Mixto) are MIT in Releases.
>
> ## The look
>
> What I mean by the "unfinished" lavacast look of that era:
>
> - The **crest** (water-lava source contact points) crystallizes into cobblestone perfectly
> - The **exterior walls** come out incomplete or just don't form
> - **Dirt and loose blocks** end up floating around the perimeter
> - Adjacent **water has holes** that never refill through a normal update
> - In the extreme: **lava frozen midair**, requiring a chunk reload to thaw
>
> If you build a lavacast in vanilla Minecraft, the cobblegen propagates outward from every water-lava contact and fills the shape cleanly. That is NOT what you see in 2b2t from this period.
>
> ## What it wasn't
>
> The hypotheses I rejected during the process:
>
> - **"Physics bug"**: too vague, no reproduction path
> - **Normal TNT**: destroys surrounding blocks too cleanly, doesn't leave debris
> - **End Crystal**: also too clean, debris doesn't survive
> - **Stuck Wither**: leaves straight tunnels, not chunky rounded damage
> - **Sponges**: would need thousands, and water refills through adjacent updates anyway
>
> None of these explained walls being half-solidified while the crest was clean.
>
> ## The breakthrough
>
> It came from a FitMC clip where he was building a cast and water/lava literally froze in midair for several seconds. He had to logout and log back in for the chunk to re-tick. That's the signature of a plugin canceling `BlockFromToEvent` on a condition, then thawing on chunk reload.
>
> The only plugin I knew of from that era that did liquid suppression on lag was **Cyberpwn's React** (originally for Spigot 1.8, early 2017). I ported it to 1.12.2, and the first test produced the crest-but-no-walls pattern immediately.
>
> Still not perfect, though. The walls were empty but the lava was still flowing out there. That's when I checked Paper for a world setting called `fastDrainLava` — it makes flowing lava evaporate much faster than vanilla. With React suppressing liquid updates AND `fastDrainLava` evaporating the flowing lava, the walls disappeared completely. The crest crystallized, the outer flow evaporated, and the look clicked.
>
> ## How the pieces fit
>
> ```
> [Player places lava source]
>          ↓
> [TpsHold keeps TPS artificially low with randomized tick intervals]
>          ↓
> [React detects continuous instability → activates freeze-all-liquid]
>          ↓
> [ActionSuppressLiquid cancels BlockFromToEvent → liquids don't flow]
>          ↓
> [Apollo enables paperConfig.fastDrainLava → flowing lava evaporates fast]
>          ↓
> [Lava2016 intercepts water-lava source contact → forms cobble controllably]
>          ↓
> [NativeRecovery thaws in batches → some cells come back late]
>          ↓
> Result: clean crest, incomplete walls, floating blocks, holes in the water.
> ```
>
> **TpsHold** is a tick throttler I wrote with a `Pulse` class that uses randomized intervals. The TPS reading oscillates like organic server lag (7.8 / 8.2 / 7.9) instead of a flat plane. It keeps the server permanently below React's `low.tps: 16.8` threshold, so React stays in continuous suppress mode.
>
> The **Apollo** layer on top of React activates `paperConfig.fastDrainLava` per world on world load and reverts it on world unload. It also runs a `NativeRecovery` background task that thaws suppressed liquids in batches, which is how you get the staggered "some walls partially formed, others didn't" look. Full spec for the Apollo layer is in `docs/plugins/react-native-fix.md` in the repo if you want to port it.
>
> **Lava2016 Mixto** is an independent plugin for a different phenomenon — the "batched" geometric look of the 2015/2016 lavacasts, before the React era. More on that below.
>
> ## The speculative part: the 2016 optimizer
>
> Clearly marking this as hypothesis.
>
> In 2015, 2b2t lavacasts looked normal — regular cobblegen propagation, no visual weirdness. In 2016, they started looking different: more geometric, more "batched" — as if crystallization was being computed in chunks rather than cell by cell. That's the look that Mojang would later officially implement in 1.13 with the FluidState rewrite, but 2b2t had it two years earlier.
>
> My guess is that Hausemaster was running some kind of fluid optimizer plugin in 2016 — probably something like `LiquidTickOptimizer` or an early fork of Paper with batched fluid logic — and it produced that look as a side effect. In 2017 he either dropped it or replaced it with the React + `fastDrainLava` combination that defines the 2017–2019 era.
>
> I have no direct evidence. Only the visual delta between 2015 and 2016 renders, and the fact that nobody from that era seems to have documented the change. If you were playing around then, or know what plugin was in use, I'd love to hear from you.
>
> To reproduce the 2016 look specifically I wrote **Lava2016 Mixto**. It intercepts `BlockPhysicsEvent` and performs the cobble generation in a controlled batched manner instead of letting vanilla propagate cell by cell. It's not a reconstruction of the original plugin (which we don't know) but it produces a visually equivalent result.
>
> ## The repo
>
> https://github.com/alexiris2010-gif/old-2b2t-recreation-suite
>
> - **TpsHold 5.1** — tick throttler with `Pulse` randomization. MIT. In Releases.
> - **Lava2016 Mixto 0.4.0** — cobblegen interceptor for the 2016 look. MIT. In Releases.
> - **React Native Fix** — spec only, no binary. Apollo layer is documented in `docs/plugins/react-native-fix.md` for anyone porting it to VolmitSoftware/React (GPL-3.0) or applying it to a historically licensed React.
> - Sample React configs in `configs/` with the exact settings.
> - Per-plugin technical docs in `docs/plugins/`.
>
> ## Asks
>
> - Confirmation or refutation of the 2016 fluid-optimizer hypothesis. If you were playing then, or know someone who was, chime in.
> - Screenshots from 2015 / 2016 / 2017 lavacasts you have around, for timeline comparison.
> - A port of the Apollo layer to the current GPL-3.0 React would benefit the whole community.
> - Ports of TpsHold and Lava2016 to 1.10/1.11 if someone wants to try.
>
> Thanks for reading. This has been a months-long hobby obsession and it feels good to have it written down.
