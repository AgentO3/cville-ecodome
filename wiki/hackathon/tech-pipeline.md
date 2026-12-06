---
type: Architecture
title: Tech pipeline
description: A proposed path from HTML or TouchDesigner through Spout or Syphon into mapping software and projectors.
status: draft
tags: [ecodome, hackathon, projection, tools]
generated: { by: cursor-cloud-agent/grok-4.7, at: "2026-12-06T12:50:00Z" }
stale_after: "2027-04-21T00:00:00Z"
sources:
  - id: hackadome-discord
    resource: /sources/hackadome-discord.md
    title: Hackadome Discord, early December
---

# The chain the channel described

The [December Discord note](../sources/hackadome-discord.md) is a discussion, not a signed stack.[^hackadome-discord]

Owen said TouchDesigner looks like a good link in the chain. It embeds a Chromium browser, so a visual can be built in HTML and JavaScript, including three.js and p5 or Processing, and then fed onward. He named frame rate, latency, and resolution as the costs of that path.

Nick, handle ndk, pointed at [Spout](https://spout.zeal.co/) for sending video between applications. James, handle Waking Dream, said that on Mac the equivalent hop is Spout or Syphon, from TouchDesigner, ComfyUI, and similar tools into mapping. He described Blendydome as Mac-only and strong for dome mapping, and MadMapper as a further mapping and control step. The operator, he said, manages cueing and how the software fits together.

Playing a finished dome master, he said, is as simple as playing a video. Interactive or generative work, including TouchDesigner and AI, needs a live test on the real projectors. He compared mapping to stitching a sweater from six pieces, and said automated mapping systems are expensive. A custom auto-map for Blendydome and MadMapper was deferred until it can be built against the real dome. His server, a Mac Studio M5 Max, has MadMapper, VDMX, TouchDesigner, Resolume, Blendydome, Cinema 4D, Blender, Unreal, and Unity.

# Beside the study's projector estimate

The [projection page](../dome/projection-and-av.md) still carries the feasibility study's planning estimate of 5 to 6 laser projectors in the 10,000 to 16,000 lumen class. James described six 5,000-lumen projectors for his inflatable, chosen to be durable and cheap to copy. Those are different arrays. Neither is the purchased system for Tom Tom.

Beginner tools are still open. Nick suggested the [Creatify VR video maker](https://creatify.ai/tools/vr-video-maker). A VR dome preview needs the right video format. A TouchDesigner or ComfyUI template might carry generative work. The channel asked how Kahlil made the existing test videos. No answer is filed.

[^hackadome-discord]: Hackadome Discord, early December
