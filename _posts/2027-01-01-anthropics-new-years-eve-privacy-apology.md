---
title: "Anthropic's New Year's Eve Privacy Apology"
date: 2027-01-01 22:07:00 -0600
---

On New Year's Eve, Anthropic's CTO and head of engineering, Rahul Patil, posted a [personal apology](https://x.com/AnthropicAI/status/2138823724597948788) for two privacy incidents the company disclosed over the past week and for being too slow to communicate directly with users.

I spent some time sorting through the actual disclosures—including [Anthropic's support article](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) and a viral thread making the rounds—to separate what happened from the noise. Most of the facts in that thread check out, though it's worth noticing that by the fourth post it turns into a pitch for the author's own AI gateway, even though API traffic wasn't affected by any of this.

Once developers started digging through Claude's app files, it actually turned out to be three separate anti-fraud mechanisms rather than two:

  * Sift (June 2024 – December 2026): Anthropic's third-party fraud-prevention provider automatically captured browser page metadata—and because Claude sets the page title to your active chat title, Sift ended up receiving chat, project, and artifact titles, some page URLs, and in limited cases mobile location data. This hit web and desktop across all plans, including Enterprise, though it did not affect the API, Bedrock, Vertex, terminal Claude Code, or Claude for Government. Importantly, full prompts and conversations were not shared. Even if a title gives away the general topic of a chat (or occasionally echoes a short prompt verbatim), that is still very different from leaking your actual prompts.
  * Umber Finch (December 15 – 27, 2026): A separate, undisclosed anti-fraud test shipped inside Claude Desktop as an encrypted binary unlocked remotely by Anthropic's servers. It ran on fewer than 10% of personal accounts (not Team or Enterprise) and ran deep local OS checks covering hardware IDs, TPM keys, disk encryption, antivirus, VPN settings, and brief keyboard/mouse activity counts. Anthropic shut it down and removed it after researchers flagged it.
  * Glistening Summit: A third, in-house browser fingerprinting script spotted while developers were already tearing apart the app caches. It checked about 23 standard browser traits at sign-in (time zone, language, approximate RAM, CPU threads, WebGL), appeared mostly dormant in the builds inspected, and was also removed.

My first reaction after reading through all of this was pretty simple: don't a lot of companies already do things like Glistening Summit and Umber Finch? And in today's world, aren't we already giving companies most of this information anyway?

To a point, yes. Browser fingerprinting like Glistening Summit is standard across banks, e-commerce sites, and SaaS apps, and with AI tools we're already voluntarily typing our thoughts and work straight into their servers.

Living in a GRC world, though, the real issue comes down to boundaries, vendor oversight, and honesty. A normal website stays inside a browser sandbox; it can't inspect your disk encryption, antivirus, or hardware serials. Shipping an encrypted desktop module that does that without telling users crosses a line most people don't expect from a chat app. And on the Sift side, it's a classic third-party risk blind spot—organizations can have airtight enterprise terms covering chat transcripts while a frontend vendor script quietly sweeps up page titles for two and a half years.

All things considered, I think it's good that Rahul Patil owned up to it directly on New Year's Eve instead of brushing it off. Publishing clear privacy principles, auditing vendor relationships, and cutting unnecessary data collection is the right start. Now we'll see how they follow through in 2027.
