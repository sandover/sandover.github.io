---
title: "Brandon Harvey: technology and product leader, Pasadena"
date: 2022-05-18T11:29:03-07:00
draft: false
toc: true
intro: |
  I've spent 25 years working different sides of the software craft: invention, design, engineering, team leadership, and product management.

  The connecting thread has been innovation: new formats like multi-touch pixel walls, gesture and spatial computing, AR and VR products, and lately, building with and for AI agents.

  I'm open to new roles, fractional leadership, and consulting. [Reach out](https://www.linkedin.com/in/sandover).
---

&nbsp;

&nbsp;


# fourier partners

**Director of AI Enablement** at Fourier Partners.

For a global sports data company, we interviewed more than 30 people, from engineers to executives, about how their technology organization works. I synthesized the interviews and wrote much of the final report: a two-year plan to turn the company into a platform business, covering product strategy, ownership and decision-making, offshore delivery, and AI adoption across the company.

For a healthcare marketing agency, I co-developed a system that manages the connections between marketing claims and medical source material. It has three parts: a Node and Postgres back end on Google Cloud, an Adobe Acrobat plugin for creating and managing annotations and the links between documents, and a web app.

I also designed and built the system's agentic document pipeline. It reads the notes in a PDF's margins, finds the passages they point to, and locates the same passages in a newer version of the document, using OCR and semantic matching. To harden it for production, I built evals to measure its accuracy, observability and cost tracking, and a visualizer for reviewing its work.

&nbsp;

&nbsp;

---

# consulting

As an independent consultant, I worked with two parts of [Keyloop](https://www.keyloop.com), which makes software for car dealers and manufacturers.

For the product organization, I interviewed product managers about how they work, then gave a talk on AI and the PM job to the whole product org, including the CTO and CPO. It covered a few core concepts for thinking clearly about AI, where the technology is headed, and how to use it on the hard parts of product work.

For the Chief Revenue Officer, I interviewed 16 people, from individual sellers to the CIO, about where AI could help. The report traced how a deal moves through the company, showed where sellers lose time (and sometimes deals), and recommended two first projects, the groundwork needed to make them succeed, and six decisions for leadership.

&nbsp;

&nbsp;

---

# shipped work

- [plasmite](https://github.com/sandover/plasmite) — easy interprocess communication for programs, people, and agents. Messages are plain JSON, in channels that live on disk, so they outlast the programs that send them. Works locally without a broker or daemon, and across machines with the same commands. Libraries for Rust, Python, Go, Node, and C, plus an MCP server for connecting agent teams.

- [ergo](https://github.com/sandover/ergo) — a planning CLI for AI coding agents. Claude Code, Codex, and friends can use ergo to break work into epics and a task graph. Plans are stored as simple, append-only JSONL in your repo. Concurrency-safe, fast, and easy to adopt as a one-liner in AGENTS.md. 50 stars and 9 forks on GitHub.

- [lite3](https://lite3.io) (*maintainer*) — a JSON-compatible binary format that programs can read and change in place, with no parsing step. I contribute performance and correctness work and help prepare releases.

- [superconnect](https://github.com/bitovi/superconnect) (*client project*) — AI-powered code generator tool to create [Figma Code Connect](https://developers.figma.com/docs/code-connect/) mappings. 24 stars on GitHub.


&nbsp;

&nbsp;

---

# softmax

In a visiting role at [SoftMax](https://softmax.com/), an AI startup doing research in Reinforcement Learning and alignment, I focused on human learning problems: how the research team exchanges ideas and learns from each other, and how newcomers get started on the platform. I built internal collaboration tools and pedagogical Python notebooks that shortened the path from cold start to real RL experiment.


&nbsp;

&nbsp;

---

# meta :: supernatural

{{< figure src="images/supernatural-hero.jpg" alt="supernatural" class="right small" >}}

**Product Manager** at Supernatural (VR fitness, acquired by Meta).

The most interesting work here was a 0 → 1 exploration of AI-powered coaching for Meta smart glasses. Instead of pre-recorded workouts, we prototyped dynamically-generated audio coaching that adapts to the user's workout in real time. In under a quarter we created new cross-org partnerships, delivered three distinct and detailed product visions, and broke ground on the first functional prototype.

I also led foundational work behind multiplayer workouts (“[Supernatural Together](https://www.youtube.com/watch?v=nPbTulVYctA)”) and drove compliance with Washington State’s “My Health My Data” law in close partnership with Meta legal.

&nbsp;

&nbsp;


---
# magnopus :: product engineering

**Director of Engineering for Product** at Magnopus. I built the US side of the company’s first product team, starting in the middle of the pandemic.

The goal was not just to ship software but to establish a durable way of working suited to ongoing product development, as distinct from the cadence of client work. The workflows I put in place helped our new cross-functional teams move quickly and deliver with rigor.

And we did ship: our AR app & platform OKO was named one of [TIME's Best Inventions of 2022](https://time.com/collection/best-inventions-2022/6229833/magnopus-connected-spaces/).

I also designed and led a structured product R&D process around the "spatial office" — how to better integrate in-office and remote work, using spatial awareness. We started with broad cross-functional brainstorming, downselected and matured the strongest ideas, then built in order to learn. Within about 90 days we activated the first prototype, an experiment in lowering barriers to serendipitous collaboration. The system would detect in-office clusters of co-located people and generate a communication channel for them, allowing remote colleagues to hail or join the conversation. 

We explored several prototypes this way. None shipped as products, but the process worked and we learned what we needed to.

&nbsp;

&nbsp;

---
# oblong industries

## mezzanine

{{< vimeo_narrow 126761247 "right small" >}}
Early version of Mezzanine circa 2015.
{{< /vimeo_narrow >}}

**Product Manager for Mezzanine**, an immersive meeting product that let distributed teams connect their rooms and collaborate as if in the same space.

Mezzanine was a flexible digital canvas — multiple data streams in any layout, integrated with digital and analog whiteboards and a range of videoconferencing systems. It found a market with a long list of Fortune 500 customers and featured forms of interaction unique in this product category.

I drove measurable improvements to core usability and led a radically simpler Mezzanine edition from concept to shipping in six months. That simpler edition served end users and made Mezzanine a better fit alongside Cisco's videoconferencing endpoints.

## client solutions {.oblong-section}

**Director of Engineering, Client Solutions**. I led an interdisciplinary team of engineers and designers who created a series of immersive environments for clients including IBM, McKinsey, and ESPN — interactive spatial experiences at massive scale, 100 million pixels rendered in realtime.

With less than a tenth of company headcount, the group regularly earned a much larger fraction of company revenue. I contributed individually, defined technical architecture, managed client relationships, and managed the team. The team maintained sustainable workloads, low turnover, and a track record of on-time delivery.

<!-- ![warehouse 1](images/warehouse-1.jpg) -->
{{< media_grid >}}
{{< figure src="https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/warehouse-1.jpg" alt="A curved wall of video screens in the Los Angeles warehouse, with an engineer testing an interactive visualization" class="small" >}}
<!-- ![warehouse 2](images/warehouse-2.jpg) -->
{{< figure src="https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/warehouse-2.jpg" alt="Large pixel walls under test in the darkened Los Angeles warehouse" class="small" >}}
{{< /media_grid >}}

## ibm watson experience centers {.oblong-section}

{{< vimeo_narrow 1255328444 "" "/images/watson-room.jpg" "IBM Watson Experience Centers" >}}
I led Oblong’s Client Solutions engineering team. [At 0:19](https://vimeo.com/1255328444#t=19s), you can see how we used three walls to tell one story.
{{< /vimeo_narrow >}}

The Client Solutions team's flagship work: a series of IBM Watson Experience Centers in New York, San Francisco, Cambridge, and Munich. IBM used them to educate customers and constituents about machine learning — through dynamic, interactive visualizations and experiential setpieces.

The centers featured large pixel walls and immersion rooms in various configurations. Interaction happened via touch, spatial pointing devices, voice, and proximity.

These [UX Design Award-winning](https://ux-design-awards.com/en/gewinner/ibm-watson-experience-centers) collaborations with IBM and partners like [Local Projects](https://www.localprojects.com/) were prototyped and developed at our warehouse in Los Angeles, in C++ and OpenGL.

<!-- disabled video: vimeo_narrow 554046018 -->


## process {.oblong-section}

Most of the client work can't be shared, but this video gives a sense of the prototyping process and some of the technical work: realtime data visualization, high-performance distributed rendering, interaction design, and systems integration.

<!-- pixel manifold  -->
<!-- disabled video: vimeo_narrow 553837077 -->
<!-- disabled video: vimeo_narrow 553837213 -->
<!-- new disco  -->
<!-- disabled video: vimeo_narrow 553868286 -->
<!-- bands -->
<!-- disabled video: vimeo_narrow 554106976 -->
<!-- flycity  -->
<!-- disabled video: vimeo_narrow 554094766 -->
<!-- brain -->
<!-- disabled video: vimeo_narrow 553839256 -->
<!-- disabled video: vimeo_narrow 553839214 -->
<!-- seismo  -->
<!-- disabled video: vimeo_narrow 410015034 -->
<!-- TED talks -->
<!-- disabled video: vimeo_narrow 553867938 -->
<!-- disabled video: vimeo_narrow 554104942 -->
<!-- botty mc botface -->
<!-- disabled video: vimeo_narrow 553749883 -->
<!-- text flow -->
<!-- disabled video: vimeo_narrow 552243800 -->
<!-- McK -->
<!-- disabled video: vimeo_narrow 554158410 -->

{{< vimeo_narrow 410829575 />}}

## greenhouse sdk {.oblong-section}

**Software Engineer**. I was a principal architect and maintainer of Greenhouse, a C++ creative coding SDK built atop Oblong's g-speak spatial operating platform. Greenhouse gave developers more approachable abstractions and faster time-to-joy than g-speak itself.

Oblong's clients came to rely on it, and it was [made available to the public](https://web.archive.org/web/20140702024803/http://greenhouse.oblong.com/) as well. The Client Solutions team used Greenhouse in production for over 5 years.

{{< vimeo_narrow 1255266211 >}}
[*Introducing Greenhouse*](https://vimeo.com/1255266211) — video by Oblong Industries, 2013.
{{< /vimeo_narrow >}}

<!-- disabled video: vimeo_narrow 553841461 -->
<!-- disabled video: vimeo_narrow 553837636 -->

{{< vimeo_narrow 414911392 />}}

## saudi aramco {.oblong-section}

{{< vimeo_narrow 280249075 "right small" />}}

An immersive geology visualization and simulation application built on Oblong's g-speak platform, controllable via gesture gloves, touchscreens, mobile devices, or web interfaces. This video shows me demonstrating work in progress on a miniature version of the real, much larger system in Dhahran, Saudi Arabia.

&nbsp;

&nbsp;


---
# accenture

## interactive wall {#accenture--interactive-wall}

"The Wall" was the earliest multi-touch, high-performance pixel wall to see daily use in public. Deployed at O’Hare, JFK, and other airports beginning in 2006, less than two years after inception. Some of these systems stayed operational for nearly 10 years.

Three people built the whole thing at the Accenture Technology Labs. We also wrote research papers on it, some still referenced in HCI literature.

I contributed to every layer: hardware prototyping, patented computer vision algorithms, physical enclosure design, a 60fps clustered rendering framework in C++/DirectX, and applications built on top of it.

![The Wall at O'Hare International Airport, with travelers stopping to use it](https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/ohare_wall_panorama.jpg)
![People pointing at and touching data on the Wall](https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/wall-image-chad.jpg)


## wall :: publications & coverage
- [O'Hare Gets Interactive Screen](https://www.wired.com/2006/05/ohare-gets-inte/), Wired, 2006 
- [Accenture Pushes the Interactive Wall](https://web.archive.org/web/20210924235623/https://www.zdnet.com/pictures/photos-accenture-pushes-the-interactive-wall/), ZDNet, 2006
- [New Accenture Technology Lands at O’Hare International Airport](https://web.archive.org/web/20230924004554/https://newsroom.accenture.com/news/new-accenture-technology-lands-at-ohare-international-airport.htm), Accenture press release, 2006  
- [Minority Report Touch Screen Now Available](https://www.thegenretraveler.com/sci-fi/minority-report-touch-screen-now-available/), The Genre Traveler, 2006  
- [Accenture's Serious Games](https://web.archive.org/web/20240128120207/https://www.elianealhadeff.com/2009/10/accentures-serious-games.html), 2009 
- [HCI research at Accenture Technology Labs](https://dl.acm.org/doi/10.1145/1358628.1358901)

## WhiteSpace

In 2008 I built WhiteSpace, a shared canvas where people could work on documents and sketch together.

{{< vimeo_narrow 1255240228 />}}
 
&nbsp;

&nbsp;

---
# public talks

- [Creative Mornings Los Angeles](https://creativemornings.com/talks/brandon-harvey), 2016
- [South by Southwest (SXSW)](https://schedule.sxsw.com/2017/events/PP65572), 2017
- [Things You Might Not Know About AI (But Should)](https://community.maivencollective.com/c/expert-workshops-discussions/things-you-might-not-know-about-ai-but-should-3ceed328-2390-4cb3-8db5-8d6a46dd7b9a), Maiven Collective, 2025


&nbsp;

&nbsp;


---
# education

- Cornell University, English, Master of Arts
- University of Utah, Computer Science, Bachelor of Science
- University of Utah, English, Bachelor of Arts


&nbsp;

&nbsp;


---
# beyond work

## art :: sagrada perihelia

An experiment in buoyant architecture, this piece was created for Burning Man 2019 and partly supported by a [Black Rock City Honorarium Grant](https://burningman.org/about/history/brc-history/event-archives/2019-event-archive/2019-art-installations/). The larger balloon is 8 feet in diameter and lit from inside by a large LED filament we created. The hundred other balloons are also lit from within by LEDs, but the delicate visual effect of this doesn't photograph well. Guess you had to be there! :) More details available at the [art project blog/newsletter](https://kraken.substack.com/).

<!-- these don't work and it's confusing -->
<!-- ![detail](kraken-detail.jpg) -->
<!-- ![dawn 1](/images/kraken-dawn-1.jpg) -->

![dawn 1](https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/kraken-dawn-1.jpg)
![night](https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/kraken-night.jpg)
![day](https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/kraken-day.jpg)
![detail](https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/kraken-detail.jpg)
![dawn 2](https://media.githubusercontent.com/media/sandover/sandover.github.io/main/static/images/kraken-dawn-2.jpg)






&nbsp;

&nbsp;


## music

==> Listen to [the cassandras](https://open.spotify.com/artist/1TagTPPJb4jhUliMdF8yik?si=V0QvhnYlQsa93vApsOKwJA) on Spotify.



&nbsp;

&nbsp;


## blog

A little blogging from time to time, [as a treat](https://kraken.substack.com).

&nbsp;

&nbsp;
