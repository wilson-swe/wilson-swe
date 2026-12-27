# Wilson

I study software engineering at Western Governors University (WGU). I’m looking for a **software engineering internship**, especially in backend systems or AI infrastructure.

## If I change one shot, why render the other four?

I added selective rendering to [Scenovyr](https://github.com/wilson-swe/scenovyr), my open-source 3D video engine. Python checks which shots are safe to reuse, Blender renders the rest, and FFmpeg assembles the video.

Reusing four shots cut median end-to-end time from **6.28 s to 1.56 s** in a [five-shot benchmark](https://github.com/wilson-swe/scenovyr/blob/main/benchmarks/phase20/RESULTS.md) on an M1 Pro. The decoded video and audio matched a full render in all five comparisons.

<p align="center">
  <a href="https://github.com/wilson-swe/scenovyr#quickstart-reproduce-the-signal-bench-demo"><img src="https://raw.githubusercontent.com/wilson-swe/scenovyr/main/docs/media/signal-bench-hero.jpg" width="480" alt="Signal Bench: a teal instrument console with an illuminated dial, rendered in Scenovyr"></a><br>
  <sub>Signal Bench · <a href="https://github.com/wilson-swe/scenovyr#quickstart-reproduce-the-signal-bench-demo">Render this scene locally</a></sub>
</p>

## More projects you can try

- **[BrechasRD](https://brechasrd.com)** · A public registry of digital threats in the Dominican Republic. I keep unconfirmed reports separate from incidents readers can verify against public sources. [Astro & TypeScript source](https://github.com/wilson-swe/brechasrd)
- **[Sparktrips](https://sparktrips.org/)** · Drivers can find packages by vehicle zone and see delivery updates live. [Express & Server-Sent Events](https://github.com/wilson-swe/Sparktrips)
- **[Floor Is Lava](https://floor-is-lava.wilsonjosea98.workers.dev/)** · A multiplayer browser game. The server decides who survives each round; the browser draws it. [TypeScript & Cloudflare Workers](https://github.com/wilson-swe/floor-is-lava)

## Two timing bugs I chased upstream

- **[Relay #2490](https://github.com/AgentWorkforce/relay/pull/2490) · Merged** — Three tests passed in sequence but failed in parallel. I fixed the tests by waiting for the receiver to finish writing its receipt, without changing production code.
- **[Gentle Shell #4083](https://github.com/Gentleman-Programming/gentle-shell/pull/4083) · Proposed** — The client gave up after 30 seconds on a review status check that could take 120. I proposed giving it five seconds beyond the provider’s deadline.
