---
type: Experience
title: Experience design field guide
description: Proposed November 2026 taxonomy of dome formats, primitives, and phone participation. It does not replace the projector decision for version 1.
status: draft
tags: [ecodome, experience, design, participation]
resource: https://agento3.github.io/cville-ecodome/assets/experience-guide.html
generated: { by: cursor-cloud-agent/grok-4.7, at: "2026-11-30T15:30:00Z" }
stale_after: "2027-03-01T00:00:00Z"
sources:
  - id: experience-guide
    resource: /sources/experience-design-guide.md
    title: Experience design field guide
  - id: v1-projector
    resource: /sources/owner-decision-v1-projector.md
    title: Version 1 projector decision
---

# What the page is

The [experience design field guide](../sources/experience-design-guide.md) is a published HTML page, version 0.3, dated November 2026. Owen added it on main in three commits on the evening of 2026-11-29 (US Eastern): the guide, then ten primitives and a composable SDK sketch, then smartphone participation and a local mockup. The page calls itself a working concept guide and says it is proposed, not an installed venue specification. Its provenance note says the taxonomy, the show ideas, and the production checks are proposed frameworks, not verified project commitments.[^experience-guide]

It does not replace Owen's 2026-11-25 decision that version 1 is a projector-based system. That decision is on the [projection page](projection-and-av.md). The guide still says the Charlottesville display architecture is not assumed finalized, and its technical baseline includes agreeing projection or LED mapping with the venue operator. Those sentences stay beside the decision. The public homepage, re-read the same week, still says LED panel. See [open questions](../questions/open-questions.md).[^v1-projector]

The guide's participation roadmap uses the labels V1 through V6 for phone features. V1 there means join-and-choose controls. That numbering is not the projector version-1 decision.

# Eight formats

The guide's formats describe what people do, not subject categories. It says education, entertainment, science, wellness, and culture can sit inside any of them.[^experience-guide]

| Format | What the guide says people do |
| --- | --- |
| Cinema | Watch a recorded fulldome piece |
| Portal | Share a live feed from another place |
| Simulator | Navigate a computational model |
| Living world | Watch an environment evolve by rules or agents |
| Playground | Change one shared world together |
| Instrument | A live artist plays the room |
| Holodeck | People and agents revise an imagined world, with moderation |
| Atmosphere | Use the room as a quiet public setting |

The [immersive content](immersive-content.md) page keeps the pilot deck, the public-site pillars, and the simulator presets. This table does not rename those programs. The guide also sketches speculative combinations, including Collective Dreaming, Future Rehearsal, Digital Terrarium, Knowledge Immersion, Ecological Mirror, Translocal Jam, Collective Memory, and Agent Civilization. It says they are starting points, not promises of a current venue.

# Ten primitives

The guide asks creators to compose capabilities instead of building a separate system for each format. The ten are Display, Sound, and Render; Simulate, Generate, Remember, and Reason; Sense and Interact; and Connect, which it treats as cross-cutting. Recipes on the page, such as planetarium or live portal, are illustrations. They are not hardware orders.

The SDK note says the capabilities should be hardware-independent, with explicit inputs, outputs, permissions, and failure behavior, and that a scene should keep rendering when an AI request is slow or unavailable. It says the contracts are proposed responsibilities, not implemented APIs, and that an agent service would manage intelligence rather than sell raw inference. A later stack on the same page mentions local renewable-powered models and federated inference. That sketch does not price the inference question left open on the [questions page](../questions/open-questions.md).

A design constraint says a conventional hemispherical projection display has one shared viewpoint and does not give every visitor a personally correct six-degree-of-freedom view. The guide favors guided perspectives and collective controls. It also says a 360-degree equirectangular video is not automatically a calibrated dome master. [Dome Tools](../tools/dome-tools.md) appears only as a linked reference. Cosm, Kinetarium, and IMERSA are named the same way. The page says those references are not partnerships.

# Phones as the participation interface

The guide's participation model is bring-your-own-device. The dome is the shared display. The phone is a controller, a sensor, a companion screen, a drawing tool, and an optional path to a personal agent. Ordinary attendance must not require a phone, a download, an account, or a sensor permission. The page asks for a spectator mode, a short join code as well as a QR code, and a loaner or staff path when participation is essential.

Eight phone controls: Select, Control, Move (with a touch fallback), Draw, Capture, Speak (with a text fallback), Inspect, and Delegate. Eight ways to combine people: direct control, votes, swarms, teams, turns, collaboration, roles, and bounded agents. Named sketches include a collective spaceship, a living aquarium, a swarm, a human orchestra, a city builder, collective dreaming, an escape room with private clues, and branching cinema. A mockup on the page switches among three of those in one browser. The page says the mockup has no live participants, no sensors, no AI generation, and no server.

The drawn architecture is local-first: browsers on an isolated Wi-Fi network, a session server that validates intents, and a dome renderer that does not wait on cloud inference. Identity is supposed to come from the session. Motion, camera, and microphone are optional. The guide says a phone does not by itself know where it is inside the dome.

The engineering targets use the proposed standing capacity of 250 as a stress case, not a certified occupancy or network limit: 250 devices, 10 to 20 motion updates per second on an active device, under 100 milliseconds from input to display at the 95th percentile, and 60 frames per second if the venue can do it. Two hundred fifty devices at 20 events per second is up to 5,000 events per second. The guide says that is a test target, not a measured result. Seated and standing figures already on the [geometry page](geometry.md) are unchanged.

Privacy notes on the guide are for this show client, not for the spatial simulator. They ask for ephemeral session identifiers, no covert recording, text alternatives, and agents that act only inside an authorization and a budget. The simulator's own rules stay on the [privacy page](../simulator/privacy-accessibility-safety.md). The simulator's camera controls stay on the [interaction page](../simulator/interaction.md).

The phone roadmap runs from join-and-choose (V1) through multiplayer, optional sensing, opt-in identity, agents, and cross-dome worlds (V6). A separate content ladder runs from a short prerecorded clip to a persisted world. Neither ladder is a purchase list, and neither selects LED panels for version 1.

[^experience-guide]: Experience design field guide
[^v1-projector]: Version 1 projector decision
