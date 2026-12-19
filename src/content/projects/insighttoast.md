---
name: "InsightToast"
venue: "UIST ’26"
year: "2026"
tagline: "Useful information, without leaving the conversation."
description: "A meeting companion that brings source-grounded text and glanceable visualizations into the flow of a conversation."
image: "/assets/insighttoast.png"
alt: "InsightToast figure showing information retrieval, peripheral presentation, and user control."
coverCaption: "InsightToast: information retrieval, peripheral presentation, and user control."
coverWidth: 2200
coverHeight: 573
order: 1
draft: false
resources: [{"label": "Paper", "icon": "file", "url": "https://doi.org/10.1145/3830398.3830522"}, {"label": "Code", "icon": "github", "url": "https://github.com/ubixgroup/InsightToast"}, {"label": "Demo", "icon": "play", "url": "https://insighttoast.vercel.app/"}, {"label": "Dataset", "icon": "database", "url": "https://zenodo.org/records/21502545"}]
---

Say someone in a meeting asks how the numbers compare elsewhere, and nobody has them on hand. Do you pause to look them up, or keep going without them?

We built InsightToast to see what happens if the search runs in the background instead. It follows the discussion, looks for relevant evidence, and brings back a short finding or a chart you can read at a glance. If something looks useful, you can open it to see the exact values, follow the citation, or find the part of the conversation that prompted it.

<video controls playsinline preload="metadata" width="1200" height="676" style="display: block; max-width: 100%; height: auto;" aria-label="InsightToast demo: exploring a chart about Canada’s historical and projected emissions">
  <source src="/assets/uploads/insighttoast-chart.mp4" type="video/mp4">
  <a href="https://www.ubixgroup.ca/p/proactively-bringing-missing-context">Watch the chart demo in the UBIX write-up</a>.
</video>

*In this clip, a participant opens a compact chart about Canada’s emissions and hovers to see the exact values.*

In our study with 16 participants, people ran an average of **1.9 manual searches per conversation with InsightToast, compared with 7.4 without it**. We also released the [43,878 Canadian parliamentary records](https://zenodo.org/records/21502545) behind the study, including the processed corpus and pre-built search index.

[Read the UBIX write-up](https://www.ubixgroup.ca/p/proactively-bringing-missing-context) for more on the design, or [see the Cheriton feature](https://uwaterloo.ca/computer-science/news/bringing-missing-data-context-into-meetings).
