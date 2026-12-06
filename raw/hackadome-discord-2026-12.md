# Hackadome Discord, November 30 to December 5, 2026

- Channel: Fellowship Discord, #hackadome
- Dates: 2026-11-30 through 2026-12-05
- Form: paraphrase of project discussion. Not a transcript.
- Filing notes: Email addresses and phone numbers were left out. A Discord attachment address was left out because those links expire. A private notebook address was left out. Surnames were left out. People are named by first name or handle.

## Goal, December 1, Owen

Owen said the aim is one or two hackathons ahead of Tom Tom Fest, April 21-25, 2027, in Charlottesville, to create experiences to showcase. He wants a dome hacker guide with examples and templates that takes someone from zero to a dome experience compatible with the Tom Tom EcoDome version-1 tech stack. He planned the hackathon itself at about two hours: time-boxed, educational, with hackathon-showcase expectations. Top experiences could graduate into a more professional event. Results would be tested in a dome as part of the event.

## Tiers, December 3, Owen

1. Hack a template with prescribed parameters and output. Stay inside guardrails. After the dome is calibrated once, it should run with little operator setup.
2. Use the tech-stack template and do something interesting. This may need custom operator calibration.
3. Work on your own, and talk to the dome operator about whether it is feasible.

Nick, handle ndk, liked templates and a casual tier with generative and realtime creation toys. He said his research mostly found film-festival or long-term residency formats, not this short shape.

Owen's operator goal: a near-foolproof recipe from an idea to a first dome experience, and, as operator, an easy way to onboard dome masters and cycle through experiences.

## Pipeline

Owen said TouchDesigner in the chain looks good. TouchDesigner has an embedded Chromium browser, so visuals can be built in HTML and JavaScript (three.js, p5 or Processing) and fed through the pipeline. He named frame rate, latency, and resolution as the trade-offs.

Nick pointed at Spout for linking applications: https://spout.zeal.co/

James, handle Waking Dream, described Blendydome as Mac-only and powerful for dome mapping, MadMapper for further mapping and control, and Spout or Syphon on Mac to take video from TouchDesigner, ComfyUI, and similar tools. He said the dome operator manages cueing and software integration. Playing a finished dome master is as simple as playing a video. Interactive or generative work, including TouchDesigner and AI, needs live testing on real gear. He compared mapping to stitching a sweater from six pieces, and said automated mapping systems are expensive.

Beginner tools stayed open. Nick suggested the Creatify VR video maker (https://creatify.ai/tools/vr-video-maker). Prototyping in a VR dome viewer needs the right video format. A TouchDesigner or ComfyUI template could carry generative workflows. The channel asked how Kahlil made the test videos. A small one-person-at-a-time prototype was mentioned from the Nashville Mini Maker Faire; a shared video shows that example at 25:54. The video address is on the resources list. No attachment file was stored.

## Testing

Owen said AR or VR lets someone verify and debug an experience without a dome. James said real events have more variables, and that professional practice is rehearsal in the actual environment. He proposed a loop: template, hack, reproduce reliably, document, test with an audience, collect feedback, revise. The framing they agreed was a live educational environment, with bumps as teaching moments, leading to a showcase.

On December 2 Owen asked how easy it is for someone to bring a finished project and get it running. Nick said the group needs to try it and find out together.

## Shift precedent

James described a format at Shift in Manhattan: three teams of AI designers, a client brief, one hour to make a finished ad asset, a competition, coding and AI work projected live, and 1920 by 1080 HD output sent into the 360 environment when time ran out. He said Shift has an AI workflow that prompts full 360 environments. Extending that to fulldome is the next thing to figure out, and it would inform the hackathon template. Owen wants a playbook for that format.

## Test dome

James said his 40-by-36-foot inflatable, about 4 to 6 hours to set up and better set up the day before, with a heater for winter work, could be set up at a place associated with Kahlil as a test environment before Tom Tom. The same playback and mapping system would port to whatever dome is used. One split he named: Pacific Domes providing the dome, and James providing the projection system. He said he has projector sources in New York. He described the inflatable as a custom dome designed to a specification by Starwood festival founders in the late 1990s, a second generation, and not for sale. He guessed a custom build might be about $15,000 to $20,000, and he marked that figure as uncertain. Limits he stated: no floor, stakes or sandbags, susceptible to wind, leaks in heavy rain, velcro doors lose air and can skew mapping when traffic is constant, a clean projection surface inside and out, best for seated shows with only sporadic door traffic.

Owen said the 50-foot dome is not easy to move on a whim, and that he likes a more portable dome. No choice between the inflatable and a 50-foot rigid dome was made.

## Dome Intelligence, December 4, Owen

Owen sketched an AI agent inside the dome: voice control to switch pre-made experiences, answer questions about the dome system and the project, and generate experiences on demand inside a recipe. He wants that to run a local model on renewable energy, and he called that uncertain.

Tina, handle HoneyBeeT, said she, Coco, Kahlil, and Shannon have been converging on a single AI dome system that moves between scheduled paid events and ambient exploratory use.

## Hack the Dome Kit, December 5, James

James shared a zip he built with Claude, about 17.9 MB. It holds participant instructions, dome templates and starting points for most software, an HTML dome preview viewer, dome tips and guides, forms for contestants and producers, and project inspirations including live voice-to-video control. It includes Clipscope, described as an AI media-library search. He said it needs a read-through, editing, and testing on each platform. It has not been reviewed in detail here. The file was not stored. A private notebook address that came with the discussion was not copied.

His dome server, a Mac Studio M5 Max, has MadMapper, VDMX, TouchDesigner, Resolume, Blendydome, Cinema 4D, Blender, Unreal, and Unity. Next steps he named: people try the kit, then a test event in the inflatable at the place associated with Kahlil, then brand the design later. A custom auto-mapping tool for Blendydome and MadMapper was deferred until it can be built with the real dome.

## Links shared

- https://fulldomefever.com/live/index.html (Kahlil: dome design tips)
- SAT dome production and research-creation residency 2027-2028: https://fddb.org/news/dome-production-research-creation-residency-2027-2028-program (the announcement's deadline is October 18, 2026, which had passed before this December discussion)
- Dome Dreaming fulldome film festival: https://jonasjohansson.se/dome-dreaming/
- TouchDesigner Meetup on dome projections, December 2022: https://www.youtube.com/watch?v=ILkzlaQrZ9w (setup example at 19:39, small prototype at 25:54)
- Derivative Creative Masterclass, full-dome production, 2025: https://derivative.ca/workshop/creative-masterclass-full-dome-production/71945
- Ars Electronica Fulldome / VR and AR Lab: https://ars.electronica.art/keplersgardens/en/fulldome/
- Fulldome Creative Network: https://fulldomecreativenetwork.com/
- Case studies of fulldome storytelling: https://www.youtube.com/watch?v=XRhqaPVmwhQ
- NewImages dome competition: https://www.newimages.art/dome
- Fulldome research group: https://michaelafrench.com/portfolio/fulldome-research-group
- Spout: https://spout.zeal.co/
- Creatify VR video maker: https://creatify.ai/tools/vr-video-maker

## Hangout

A virtual group hangout was planned for a Monday. The channel notes used here do not fix that Monday to a calendar date or a clock time.
