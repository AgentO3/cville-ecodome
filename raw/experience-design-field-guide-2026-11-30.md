# Experience design field guide

Read 2026-11-30 from the repository file `site/assets/experience-guide.html`, which is also published at https://agento3.github.io/cville-ecodome/assets/experience-guide.html

The page was added on main in three commits by Owen on the evening of 2026-11-29 (US Eastern), which is 2026-11-30 UTC: publish the standalone guide, add ten dome primitives and a composable SDK framework, then add smartphone-first bring-your-own-device interaction, architecture, and an interactive mockup. This note paraphrases the published page. It does not copy the page's scripts.

The page calls itself the EcoDome Experience Design Field Guide, version 0.3, a working concept guide dated November 2026. It says it is proposed, not an installed venue specification. A provenance note says the draft synthesizes EcoDome experience-design discussions and that the taxonomy, experience ideas, implementation guidance, and production checks are proposed frameworks, not verified project commitments. It says to confirm media rights, display requirements, venue access, and technical feasibility before production.

## Medium

The guide treats the dome as a shared public display with a community audience, and says to design the relationship between people and the environment before choosing technology. Six principles: shared immersion without headsets; the room becoming a landscape, stage, archive, or simulated world; audience input changing one common world; connection across venues; agents used when useful; a world that can persist between visits.

A design constraint says a conventional hemispherical projection display has a shared viewpoint and does not give each visitor an individually correct six-degree-of-freedom view. It favors guided perspectives, collective controls, and experiences that stay legible away from the center.

## Eight formats

These are experience formats, not subject categories. The guide says education, entertainment, science, wellness, and culture can appear in any of them.

1. Cinema. Recorded fulldome film, spatial documentary, or music video. Build with dome-master media, calibrated playback, and spatial audio.
2. Portal. A live feed of another place or event. Build with immersive capture or a panoramic feed.
3. Simulator. A navigable computational model, such as a planetarium, virtual travel, or a digital twin.
4. Living world. An environment that evolves by rules, data, or agents.
5. Playground. Visitors change a shared world. The guide's first prototype sketch is a cooperative game about restoring a virtual watershed.
6. Instrument. A live artist plays the space.
7. Holodeck. People and agents describe, build, and revise a shared imagined world, with moderation and a conventional renderer.
8. Atmosphere. A quiet setting for public life rather than a show that demands attention.

## Ten primitives and a proposed SDK

The guide says formats describe what people do, and primitives are reusable capabilities. It says to compose primitives instead of building a separate system per format. The ten, with the guide's groups:

- Display, Sound, Render (expression).
- Simulate, Generate, Remember, Reason (cognition).
- Sense, Interact (perception).
- Connect (network, described as cross-cutting rather than a final stage).

An SDK note says these should be composable and hardware-independent, with explicit inputs, outputs, permissions, and failure behavior. A scene should keep rendering when an AI request is slow or unavailable. The contracts are proposed interface responsibilities, not implemented APIs. The guide says the agent service manages intelligence and is not a raw inference product, and that creators program the reality the dome expresses rather than the underlying hardware.

Illustrative recipes, not hardware requirements: 360° cinema (display, sound); planetarium (render, simulate, display, sound); immersive game (sense, interact, simulate, render, display, sound); live portal (connect, display, sound); generative art (generate, render, display, sound); ecological mirror (sense, simulate, generate, render, display); holodeck (reason, generate, render, interact, remember, display); persistent intelligent world (all ten).

## Phone participation

The guide's participation model is bring-your-own-device. The dome is the shared display. The phone is a controller, sensor, companion display, creative tool, and optional gateway to a personal agent. The browser does not need to render the immersive scene.

It says ordinary attendance must not require a phone, a download, an account, or a sensor permission. It asks for large, dark controls, short interactions, accessible alternatives, a spectator mode, a short URL or join code as well as a QR code, and a staff-assisted or loaner option when participation is essential.

Eight phone controls: Select (votes, quizzes, branches); Control (joysticks, buttons, sliders); Move (tilt or orientation, with a touch fallback); Draw; Capture (permissioned camera or upload); Speak (opt-in voice, with a text fallback); Inspect (captions, translations, maps, private clues); Delegate (a personal agent acting inside authorized rules).

Eight ways to turn individual intent into a shared outcome: direct control, democracy, swarm, teams, turn-taking, collaboration, role-based asymmetry, and delegation. The guide says different roles or private information can be used to encourage face-to-face collaboration.

Named phone-centered sketches, all proposed: Collective Spaceship, Living Aquarium, Swarm Intelligence, Human Orchestra, Collective City Builder, Collective Dreaming, Immersive Escape Room, Collective Cinema. A local mockup switches among Spaceship, Aquarium, and Holodeck. The page says that mockup is a single-browser illustration with no live participants, no sensor capture, no AI generation, and no backend.

Local-first architecture, as drawn: attendee browsers; a managed local Wi-Fi network with HTTPS and WebSockets; a session and interaction server (short-lived identity, roles, schema, validation, rate limits, reconnects, world state); world simulation, social coordination, and agents; a real-time dome renderer. Ordinary interaction must not depend on cloud inference. The guide says participant identity should come from the authenticated session, and that rendering should stay independent of AI response time.

Browser tiers: touch, forms, canvas, and WebSocket are the core; motion, camera, microphone, haptics, and sound are optional with fallbacks; indoor positioning and Bluetooth or NFC are later and are not an early dependency. The guide says phones do not provide reliable dome-relative six-degree-of-freedom position by default.

Engineering targets use the proposed 250-person standing capacity as a design stress case, not a certified network or occupancy limit: 250 concurrent devices; 10 to 20 motion updates per second per active device; under 100 milliseconds input-to-display at the 95th percentile; 60 frames per second if the venue supports it. A load-test note says 250 devices at 20 events per second is up to 5,000 events per second at the server. The guide says that figure is a test target, not measured throughput.

Privacy and safety notes on the page: ephemeral session identifiers by default; no covert recording; explain camera and microphone use before capture; large targets and non-phone participation; validate messages and moderate public contributions; do not require walking while watching a phone; personal agents act only with scoped authorization and a resource budget.

The participation roadmap is labeled V1 through V6. V1 is join and choose: QR code plus a short join code, anonymous sessions, voting, buttons, sliders, and text. V2 is server-authoritative multiplayer. V3 adds optional motion, drawing, and permissioned uploads. V4 is opt-in identity and persistent artifacts. V5 is personal agents. V6 is cross-dome participation. This V1 is a phone-feature stage. It is not the November 25 decision that the first dome version is projector-based.

The guide names Kinetarium, the WebSocket API, device orientation events, media permissions, and the vibration API as design references, not as evidence of installed EcoDome capabilities.

## Build path and display baseline

A separate stack proposes one spatial operating system: people and personal agents; experience orchestration; eight engines (media, world, agents, generation, social input, network, memory, ecology); a physical interface of calibrated display, spatial audio, lighting, and optional haptics and airflow; then cloud compute plus community inference, including local renewable-powered models and eligible federated inference. That last layer states an architecture sketch. It does not price an inference data center.

The technical baseline says to agree with the venue operator on dome geometry, orientation, projection or LED mapping, dome-master resolution and frame rate, color, audio layout, playback format, and input protocol. It says a 360-degree equirectangular video is not automatically a calibrated hemispherical dome master. It says the actual Charlottesville display architecture is not yet assumed finalized. That sentence does not withdraw the November 25 projector decision. The page's own provenance says the guide is not a verified project commitment.

Six content generations: watch a short prerecorded dome-master clip; add a real-time shared camera; add one audience input; connect a second venue or remote feed; add agent-assisted editing with approvals; persist world state. A ten-item production checklist is local to the browser session. A composer offers five independent choices and says there are 2,016 configurations, some of which may be impractical. Selections stay in the browser. No AI service, analytics, or login is required for the composer.

Idea-library sketches, labeled speculative and not promises of current venue capability: Collective Dreaming, Future Rehearsal, Digital Terrarium, Knowledge Immersion, Ecological Mirror, Translocal Jam, Collective Memory, Agent Civilization.

The resources section links the official EcoDome site, this knowledge graph, the spatial simulator, IMERSA, Cosm, Kinetarium, Three.js, and the wiki page on Dome Tools. It says external references are starting points, not endorsements or claims of partnership.
