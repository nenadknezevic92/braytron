---
title: Getting a feature tree back from old STEP files: Fusion Auto Timeline, Backflip and SolidCraft compared
seoTitle: STEP to feature tree: Fusion, Backflip, SolidCraft
description: Fusion can now rebuild features on imported parts. How it compares with Backflip and SolidCraft, and what to test before you rely on it.
date: 2026-11-30
tags: existing CAD, STEP import, Autodesk Fusion, tracker update
---

Most engineers don't start from a blank screen. You start from a supplier's STEP file, a part a colleague modelled in another system ten years ago, or a scan of a worn casting. All of those arrive as dead geometry: the shape is right, but there is no feature tree, so changing a hole diameter means patching faces instead of editing a number. That is why "work on existing CAD" is one of the six columns in our tracker, and why it moved this week. Autodesk Fusion now uses AI to put a feature history back onto imported parts, and SolidCraft joins the tracker with solid STEP import but no history.

## What Fusion's Auto Timeline actually does

Auto Timeline arrived in the [October 2026 Fusion update](https://www.autodesk.com/products/fusion-360/blog/top-5-features-october-2026-fusion-update/). You import a part without history and Fusion recognises features and turns them into ordinary timeline entries. Autodesk lists what it recognises today: extrudes, revolves, chamfers, fillets, holes and basic sweeps. It is just as clear about the limits: the tool is "built for quick model adjustments, not full rebuilds", and more feature types are promised later.

That is an honest scope, and it is useful. A typical machined bracket or turned shaft is made almost entirely of those features. A cast housing with drafted, blended surfaces, or a part full of variable fillets, is not. Expect the first group to come back editable and the second to come back partly rebuilt, with dead faces left in between.

Two related items are not shipped, and it is worth keeping them apart. AutoAssemble, which is meant to recognise imported components and create assembly relationships between them, was shown at Autodesk University, but Autodesk's own [announcement](https://www.autodesk.com/products/fusion-360/blog/ai-powered-workflows-coming-to-autodesk-fusion/) says those capabilities are forward-looking and still in development. DEVELOP3D's [AU report](https://develop3d.com/ai/autodesks-most-ambitious-ai-play-yet/) adds that a standalone Autodesk Assistant is expected next year, and that an Nvidia demo of agents modelling in Fusion and producing 2D drawings with a parts list was only a demo.

What does ship is the Autodesk Assistant inside Fusion, which since March can [create and change designs from plain-language requests](https://www.autodesk.com/products/fusion-360/blog/autodesk-assistant-enters-a-new-era/). Autodesk says it maps each request onto normal Fusion operations and keeps the parametric history. Put that together with Auto Timeline and you get a workflow that matters: import a dumb STEP file, rebuild its features, then ask for the change in words.

## Tracker changes this week

For [Autodesk Fusion AI](/contenders/autodesk-fusion-ai/), "work on existing CAD" moves from Not verified to Partly, because Auto Timeline is shipped but limited to simple feature types. "Editable feature tree" moves to Yes, because AI edits land in Fusion's normal timeline. Assemblies are now marked Planned because of AutoAssemble. That brings Fusion to 6 of 12 points, level with [Zoo](/contenders/zoo/). They get there differently: Zoo is stronger at creating parts from text, and Fusion is stronger at drawings and at taking in geometry you already have.

[SolidCraft](/contenders/solidcraft/) enters at 5 points. It is open-source parametric CAD that AI agents drive through an [MCP server](https://github.com/tangency-labs/solidcraft/blob/main/docs/mcp.md), which we covered [last week](/news/ai-agents-driving-real-cad-kernels-solidcraft/). Its README describes an [editable parametric timeline](https://github.com/tangency-labs/solidcraft/blob/main/README.md), and its [roadmap](https://github.com/tangency-labs/solidcraft/blob/main/ROADMAP.md) says joints and motion studies already work, while placement rules and linked sub-assemblies are still being built. Drawings are not in the app yet: as of 25 October, 3 of the 21 pieces in that milestone were built. Part creation counts as Partly because SolidCraft has no model of its own; the agent you connect does the modelling, so results depend on that agent.

## Three ways to bring old geometry back to life

**Fusion Auto Timeline** starts from B-rep geometry such as STEP and works inside the system you may already pay for. Best fit: prismatic and turned parts you need to adjust quickly.

**Backflip AI** starts from meshes and scans instead. DEVELOP3D [reports](https://develop3d.com/ai/backflip-ai-reverse-engineering/) that it turns an STL or scan into a feature-tree model, runs on the web and as a Fusion add-in, and costs from $20 a month. The company's own estimate is about $10 and one to five minutes per part, and it says it works best on moderately complex 3-axis milled and turned parts. Those are vendor figures, not a test. Best fit: worn or legacy parts that exist only physically.

**SolidCraft** [opens STEP files](https://github.com/tangency-labs/solidcraft/blob/main/docs/step-import.md), including whole assemblies, and keeps their product structure as nested components. The imported shapes have no feature history, though. You can add new features on top of them, but you can't edit what was already there. Best fit: trying agent-driven modelling on real parts without paying for a licence.

None of the three gives you back the design intent of the original modeller. A rebuilt hole is a hole feature, but it doesn't know it was meant to line up with a mating part. You still have to put back the relations and parameters that matter.

## What this means in practice

If you work in Creo and receive STEP files from suppliers, Fusion's Auto Timeline is now the most practical AI route to editable geometry. It doesn't replace Creo, but it is a cheap way to make a quick change to a supplier part without remodelling it. Before you trust it, test it on three parts you know well: a prismatic bracket, a turned part and something with drafts or blends. After the rebuild, change one hole and one fillet and check that nothing else moves. Count how many faces stayed dead. That number tells you whether you saved time.

For physical parts with no CAD at all, Backflip is the tool to try, and its pricing makes a pilot cheap. For anything beyond single parts, keep expectations low: no contender on the tracker yet rebuilds an imported assembly with working mates. AutoAssemble is the one to watch, but it hasn't shipped. See how the incumbents compare on our [AI alternative to Creo](/ai-alternative-to-creo/) page, and follow the [tracker](/#tracker) for when that column turns green.
