---
name: "AInsight"
venue: "CUI ’25"
year: "2025"
tagline: "Augmenting conversations with relevant evidence from the meeting’s knowledge base."
description: "AInsight follows a live conversation and retrieves evidence from a knowledge base to help people weigh the options they’re discussing."
image: "/assets/ainsight.png"
alt: "AInsight prototype displaying findings, sources, and details from a simulated conversation."
cover: "/assets/uploads/ainsight/ainsight-system-overview.png"
coverAlt: "AInsight transcribes a doctor–patient conversation, extracts details, and uses them to retrieve information for the doctor’s screen."
coverCaption: "How AInsight works, illustrated with a simulated doctor–patient conversation. We used Health Canada data as the knowledge base."
coverWidth: 2763
coverHeight: 1325
order: 2
draft: false
resources: [{"label": "Paper", "icon": "file", "url": "https://doi.org/10.1145/3719160.3737633"}, {"label": "Code", "icon": "github", "url": "https://github.com/ubixgroup/AInsight"}]
---

You’re weighing a couple of options with a colleague when it occurs to you that another team ran into a similar problem last year. What did they try? How did it work out? Somewhere in your organization’s knowledge base, there might be a report on exactly that.

Could a system following the conversation recognize when that earlier experience might be useful and bring the relevant findings into the discussion?

That’s what we set out to explore with AInsight. I built the prototype at Waterloo with Shakiba Amirshahi, [Matt Brehmer](https://mattbrehmer.ca/), and Anamaria Crisan. As people spoke, AInsight kept track of the problem they were discussing and the options they were considering. It used that context to search the meeting’s knowledge base and synthesize what it found into short insights, each shown alongside its source.

For our case study, we read simulated doctor–patient dialogues aloud. In one example, the discussion turned to pain relief, and we could trace a finding all the way back to [individual questions in a Health Canada survey](https://arxiv.org/html/2507.09100v1#S4.F4).

In trying it ourselves, we realized our pipeline was often too slow for a live conversation. It ran every 20 seconds, with transcription, information extraction, retrieval, and synthesis happening one after another. By the time a finding showed up, we could already be talking about something else. And even when it arrived on time, a short paragraph was surprisingly hard to read while listening to someone.

How could we get the information to people while it was still relevant and make it glanceable enough to use mid-conversation? That question led us to [InsightToast](/projects/insighttoast/).
