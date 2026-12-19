---
name: "InsightToast"
venue: "UIST ’26"
year: "2026"
tagline: "Proactive information retrieval, synthesis, and glanceable visualization in live meetings."
description: "InsightToast follows the discussion and proactively turns evidence from meeting documents and the web into glanceable text and interactive charts."
image: "/assets/insighttoast-thumbnail.webp"
alt: "InsightToast interface showing a conversation question, sourced insights, and a chart about corporate tax rates."
cover: "/assets/uploads/insighttoast/insighttoast-interface.png"
coverAlt: "A meeting with four people, notifications, a sidebar comparing corporate tax rates, and the transcript."
coverCaption: "Glanceable text and interactive charts appear alongside the conversation. Each links to its sources and the remark that prompted it."
coverWidth: 2024
coverHeight: 1044
order: 1
draft: false
resources: [{"label": "Paper", "icon": "file", "url": "https://doi.org/10.1145/3830398.3830522"}, {"label": "Code", "icon": "github", "url": "https://github.com/ubixgroup/InsightToast"}, {"label": "Demo", "icon": "play", "url": "https://insighttoast.vercel.app/"}, {"label": "Dataset", "icon": "database", "url": "https://zenodo.org/records/21502545"}]
---

Sometimes it’s only halfway through a meeting that you realize which slide you should’ve prepared.

Say your team is deciding where to expand next. You’ve put together a few charts comparing the cost of doing business across the G7 countries. A colleague suggests looking at the rest of the G20 as well. How would the numbers compare?

You could get back to everyone after the meeting. But it would be quite nice to have that chart *now*, while you’re all there to discuss it.

Think about what went into preparing that first chart. You had to **access** the data, **analyze** it to see how the countries compared, and figure out how to **present** it to your colleagues. In a data-rich meeting, a single follow-up question can have you doing all of that again, this time while someone’s still talking to you.

When I’m working on my own, I can go back and forth between a report, a spreadsheet, and an AI assistant at my own pace. In a meeting, the more time I spend doing that, the less I’m following the very discussion I’m trying to contribute to.

How much of that work could we offload to AI agents while keeping the conversation front and centre?

That’s the question [Matt Brehmer](https://mattbrehmer.ca/) and I explored with **InsightToast**, a system I built as part of my master’s research at Waterloo.

## From a passing comment to a chart

We used this scenario in our [video](https://www.youtube.com/watch?v=CMbtV4WmXAA). At one point, Matt wonders aloud how fiscal conditions compare across the two groups of countries. Nobody asks InsightToast to do anything. A small notification (a *toast*) appears with the title *International Corporate Tax Rates*.

<figure class="reading-figure">
  <video data-play-in-view muted loop playsinline controls preload="metadata" width="800" height="900" style="display:block;width:100%;max-width:440px;height:auto;margin:auto;border-radius:12px" aria-label="A participant opens the International Corporate Tax Rates notification to see a bar chart in the sidebar." src="/assets/uploads/insighttoast/01-toast-to-insight.mp4"></video>
  <figcaption>Opening a toast reveals the comparison alongside related findings from the discussion.</figcaption>
</figure>

What I find interesting here is that Matt never mentioned corporate tax rates. He was talking about fiscal conditions. Given that the team was deciding where to expand, corporate taxes were one way to make that comparison more concrete.

As people speak, InsightToast keeps track of the topics they’re discussing and the decisions they’re working toward. A group of language model agents uses that context to spot gaps in what the group knows. A single remark can prompt several searches in parallel, across past meeting transcripts, reports in the team’s knowledge base, and the web.

<figure class="reading-figure">
  <img src="/assets/uploads/insighttoast/insighttoast-pipeline.png" alt="The pipeline interprets speech in context, runs parallel searches, and selects text or chart synthesis based on the evidence." width="2024" height="472" loading="lazy" decoding="async">
  <figcaption>The pipeline assesses the conversation, retrieves evidence, and decides whether to synthesize text, a chart, or both. A search can also end without a toast.</figcaption>
</figure>

The same evidence can be useful in more than one form. Here, InsightToast summarized the decline in average corporate tax rates in a short piece of text. It also generated a bar chart so the team could compare individual countries across several years.

## How much can you take in at a glance?

I [wrote recently](https://www.linkedin.com/feed/update/urn:li:activity:7538249029365702656/) about how [OpenAI Dots](https://learn.chatgpt.com/docs/dots) and [Claude Duet](https://claude.com/resources/articles/claude-duet) bring proactivity to asynchronous work. An agent can pick up on something that needs my attention while I’m away from my desk. I can take a look when I get back.

What does proactivity look like in a synchronous conversation? If you and I are weighing our options, that chart is most useful *before* we settle on one. And if it takes me a minute to make sense of it, I’ve just missed a minute of your argument.

That’s where **glanceability** comes in. When we tried our earlier prototype, [AInsight](/projects/ainsight/), we found that even a few lines of text could be a lot to read while listening to someone.

In InsightToast, you can skim the title of a toast and keep talking. The insight stays in the sidebar, grouped by topic, so you can come back to it. We capped text insights at 280 characters and made the charts interactive so you could spot a trend at a glance and check an exact value when you needed it.

<figure class="reading-figure">
  <video data-play-in-view muted loop playsinline controls preload="metadata" width="1200" height="676" style="display:block;width:100%;height:auto;border-radius:12px" aria-label="A participant expands a chart of Canadian emissions and hovers over the 2030 target to read its value." src="/assets/uploads/insighttoast/05-chart-inspection.mp4"></video>
  <figcaption>Here, someone checks the 2030 target against Canada’s historical emissions.</figcaption>
</figure>

There are two things I’d want to know before bringing a chart like this up in a meeting. *Where did these numbers come from?* And, since the system looked them up on its own, *what did we say that prompted it to do so?*

Clicking a citation opens the source document. Clicking the quotation marks takes you back to the relevant part of the transcript.

<figure class="reading-figure">
  <video data-play-in-view muted loop playsinline controls preload="metadata" width="1200" height="676" style="display:block;width:100%;height:auto;border-radius:12px" aria-label="The transcript opens beside the tax chart and highlights Matt’s comment about the G7 and G20." src="/assets/uploads/insighttoast/06-transcript-grounding.mp4"></video>
  <figcaption>The tax comparison links back to Matt’s comment about expanding beyond the G7.</figcaption>
</figure>

And when you say, “Have a look at this,” you can bring the same chart into focus on everyone’s screen.

<figure class="reading-figure">
  <video data-play-in-view muted loop playsinline controls preload="metadata" width="1200" height="676" style="display:block;width:100%;height:auto;border-radius:12px" aria-label="Abhi brings an emissions chart into focus for Leo and Sam, then pins it for the group." src="/assets/uploads/insighttoast/03-shared-focus.mp4"></video>
  <figcaption>One chart, as seen by three people in the meeting.</figcaption>
</figure>

## What happened when people tried it?

We invited 16 people to discuss housing and healthcare policy with a member of our research team. Each person had two 15-minute conversations. In both, they could search [Canadian parliamentary records](https://zenodo.org/records/21502545), ask a chatbot, or search the web. In one, they also had InsightToast.

With InsightToast, participants ran fewer searches themselves (1.9 vs. 7.4 per conversation) and included more citations in their written justifications (2.31 vs. 1.25 on average). They also reported feeling more informed.

What people found glanceable varied. Some told us the charts helped them make sense of statistics quickly. Others preferred the short text snippets. One participant described skimming the titles to decide what to open.

One comment in particular brings me back to that missing slide.

> “We can actually discuss it in the meeting, and just not postpone it to the next meeting, after I’ve done the research.”

Matt and I wrote more about the design on the [UBIX blog](https://www.ubixgroup.ca/p/proactively-bringing-missing-context). You can also [try InsightToast](https://insighttoast.vercel.app/) with a recorded meeting.
