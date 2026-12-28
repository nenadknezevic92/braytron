---
title: Claude 3D Builds gets simple parts right, but HappyCAD is the one that joins the tracker
seoTitle: Claude 3D Builds and HappyCAD: AI CAD compared
description: Anthropic's new 3D tool made 8 of 8 dimensioned parts correctly in one test. Why it stays off our list, and why HappyCAD enters at 7 of 12.
date: 2026-12-28
tags: text to CAD, Claude 3D Builds, HappyCAD, tracker update
---

A general chatbot can now make a dimensioned part you can open in your CAD system. That is the news of the week, and it is worth testing. But a correct solid is only the first of the six things an engineer needs. Measured against the other five, a less famous tool, HappyCAD, covers more ground on paper, so that is the one we added.

One thing to know first: Braytron's weekly articles are drafted with Claude, which is made by Anthropic, the company behind 3D Builds. We scored it by the same rules as everyone else, and every claim below links to its source.

## What Claude 3D Builds does

Anthropic [released 3D Builds in beta on 21 December](https://claude.com/changelog/design-3d-parts-in-claude) for its Pro, Max and Ultra plans. You start from a description, photo, sketch or CAD file, ask for changes, and export STL, 3MF or STEP. According to the [help page](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds), you can also set exact sizes for parts, take measurements, cut sections and open STEP files up to 400 MB.

The same page is clear about the limits:

- STEP exports carry the shape but no feature history.
- Stress tests look at one part at a time and ignore joints, tipping and sudden impacts.
- Scans and other meshes can't be exported as STEP.
- A STEP export can still contain data from parts you deleted. Check this before you send a file to a supplier.

## What the first test shows

TechDraw AI [ran the same prompts through 3D Builds and its own product](https://techdrawai.com/blog/claude-3d-builds) and published the results on 25 December. It sells a competing tool, which makes a good result for Claude more believable, but it is still a small vendor test.

- **Parts:** Claude got 8 of 8 dimensioned parts right, at about 72 seconds each. To pass, the volume had to be within 1 percent and the size within 0.3 mm.
- **Edits:** five changes in a row on a lever link ended at the correct volume.
- **Assembly:** a three-body hinge opened through 180 degrees with no overlap.
- **Drawings:** two PDF drawings had every value correct. Claude wrote them with code, and Anthropic does not list drawings as a feature of 3D Builds.

Each Claude prompt ran only once, so the test says nothing about consistency. Nothing was printed, machined or loaded either.

By our rules that is Yes for creating parts, and Partly for editing, assemblies and existing CAD. Drawings get no points, because they are not a documented function. The total is 5 of 12. The lowest score on our list is now 6, so 3D Builds goes on the watchlist. The missing feature tree is the real gap: once the STEP file is in Creo or SOLIDWORKS, you are back to dead geometry.

## HappyCAD enters at 7 points

[HappyCAD](/contenders/happycad/) launched [in November](https://www.ycombinator.com/launches/Xci-happycad-design-hardware-10-faster-every-mechanism-proven) and we mentioned it last week, when it built a bicycle that fell apart on close inspection. We had not scored it. This week we read its documentation, and it covers more of the job than we gave it credit for.

- **Feature tree: Yes.** It keeps the [full parametric history](https://www.happycad.ai/en/faq), and you can [edit designs in a built-in editor](https://www.happycad.ai/docs/design/edit). That editor is SolidCraft, the open-source CAD [we also track](/contenders/solidcraft/).
- **Drawings: Yes.** Since 3 December it makes [dimensioned sheets with GD&T as DXF and PDF](https://www.happycad.ai/docs/drawings/3d-to-2d-gdt), to ASME or ISO. A dimension it could not measure from the model is marked ASSUMED, which is a sensible habit.
- **Existing CAD: Partly.** It can [add features to an imported STEP file](https://www.happycad.ai/docs/design/edit) and draw it, but the file arrives without its original history.
- **Assemblies: Partly.** It checks [every pair of parts for collisions](https://www.happycad.ai/docs/design/assemblies). Mates are not described.
- **Create: Partly.** In [engineering.com's bicycle test](https://www.engineering.com/a-smorgasbord-of-text-to-cad-agents-and-more-ai-for-engineers/), many parts overlapped or did not connect.

That makes 7 of 12, level with [Leo AI](/contenders/leo-ai/) and [MecAgent](/contenders/mecagent/). As with those two, most of the score rests on the vendor's own documents. There are two practical catches. HappyCAD is still [invite-only](https://www.happycad.ai/en/faq), and its feature history does not leave HappyCAD: SOLIDWORKS or Fusion gets a STEP file without a tree.

We rank eight contenders at most, so Backflip AI, with 5 points, leaves the ranking. It remains in our [tool shortlist](/#shortlist), because turning scans into CAD is still a job it is built for.

## Also this week

- **Zoo's mates have slipped.** Its [roadmap](https://zoo.dev/roadmap), updated on 17 December, now targets assembly mates for the first quarter of 2027. When we last checked, the target was the end of 2026. Drawings are in progress for the same quarter, so that cell moves to Planned. [Zoo](/contenders/zoo/) stays at 6.
- **MecAgent 2.20** came out [on 21 December](https://mecagent.com/release). Drawing jobs can now run in the background in NX, as they already did in SolidWorks and Inventor. The score stays at 7.
- **SolidCraft** is up to [version 0.72](https://github.com/tangency-labs/solidcraft/releases). Mates between flat faces no longer push a part sideways, and STEP exports can include GD&T. The score stays at 6.

## What this means in practice

- **If you need a quick fixture, bracket or spacer**, 3D Builds is worth a try if you already pay for Claude. Give every dimension, export STEP and measure it in your own CAD before you make anything.
- **If the part will be revised later**, model it where the feature tree lives. A STEP file from any of these tools has to be rebuilt or patched when the design changes.
- **If you want to try HappyCAD**, ask for an invite and test it with one of your own STEP files. Request a drawing, then count the wrong and ASSUMED dimensions.
- **Creo and AutoCAD users**: neither tool replaces your seat. The full picture is on our [Creo page](/ai-alternative-to-creo/) and [AutoCAD page](/ai-alternative-to-autocad/).
- **Everyone**: run the same prompt three times. One correct part shows that a tool can do it. Three identical ones begin to show that you can rely on it.
