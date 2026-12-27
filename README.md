<h1><img src="assets/wilson.svg" alt="Wilson — Backend systems &amp; AI infrastructure"></h1>

I’m studying software engineering at Western Governors University (WGU) and **looking for an internship**.

[BrechasRD](https://github.com/wilson-swe/brechasrd) · [Sparktrips](https://github.com/wilson-swe/Sparktrips) · [Floor Is Lava](https://github.com/wilson-swe/floor-is-lava) · [Scenovyr](https://github.com/wilson-swe/scenovyr)

## [BrechasRD](https://brechasrd.com/)

**How do you warn people about a possible data breach without reporting it as a fact?**

I built BrechasRD to track data breaches, phishing, and scams in the Dominican Republic. Reports still under review appear separately under *En verificación*. Each verified incident links to public sources readers can check for themselves.

The site uses Astro and TypeScript. I [configured Cloudflare Pages](https://github.com/wilson-swe/brechasrd/pull/33) to publish the exact files that passed CI, without a second build.

[Browse the registry](https://brechasrd.com/) · [Read the English overview](https://github.com/wilson-swe/brechasrd/blob/main/docs/README.en.md) · [View the code](https://github.com/wilson-swe/brechasrd)

## Open-source contributions

- **[Agent Relay #2490](https://github.com/AgentWorkforce/relay/pull/2490) · Merged** — Three tests passed in sequence but failed in parallel. I fixed them by waiting for the receiver to finish writing its receipt, without changing production code.
- **[Gentle Shell #4083](https://github.com/Gentleman-Programming/gentle-shell/pull/4083) · Proposed** — The client timed out after 30 seconds on a status check the provider had 120 seconds to complete. I proposed a 125-second timeout for that check alone.

## More projects

- **[Sparktrips](https://sparktrips.org/)** · Find packages by vehicle zone in the browser demo. The [local Express app](https://github.com/wilson-swe/Sparktrips) streams delivery updates with Server-Sent Events.
- **[Floor Is Lava](https://floor-is-lava.wilsonjosea98.workers.dev/)** · A browser survival game for up to four players. Phaser draws the arena while a Cloudflare Durable Object runs each multiplayer room.

## Past project: [Scenovyr](https://github.com/wilson-swe/scenovyr)

I added selective rendering to my 3D video engine built with Python, Blender, and FFmpeg. In a [five-shot benchmark](https://github.com/wilson-swe/scenovyr/blob/main/benchmarks/phase20/RESULTS.md) on an M1 Pro, reusing four shots cut median end-to-end time from **6.28 s to 1.56 s**. Decoded video and audio matched a full render in all five comparisons.
