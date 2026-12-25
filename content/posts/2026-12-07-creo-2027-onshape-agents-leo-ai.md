---
title: Creo 2027 places your bolts, Onshape gets agents, and Leo AI joins the tracker
seoTitle: Creo 2027 AI Assistant, Onshape agents and Leo AI
description: What PTC announced at PTC NEXT for Creo and Onshape, what still doesn't exist, and why Leo AI enters our tracker at 7 points.
date: 2026-12-07
tags: PTC Creo, Onshape, Leo AI, tracker update
---

If you work in Creo every day, the question that matters is simple: when will the AI inside Creo start doing modelling work for you, instead of telling you where the menu is? PTC gave a partial answer last week at PTC NEXT in Barcelona. Creo 2027 moves the assistant from chat to the model itself, and Onshape gets agents. At the same time, a third-party tool that plugs into Creo and SolidWorks, Leo AI, documents more of our six capabilities than any contender we have ranked so far. Here is what is real, what is only announced, and what to test.

## What PTC announced for Creo 2027

PTC [announced Creo 2027 on 1 December](https://www.ptc.com/en/news/2026/ptc-advances-the-future-of-ai-driven-product-design-at-ptc-next) at PTC NEXT Barcelona. The headline is a model-aware Creo AI Assistant. In practice that means five things:

- **Predictive sketch constraints**: the assistant suggests the geometric constraints you are likely to add to a sketch.
- **Predictive assembly placement**: it finds where common fasteners such as bolts, nuts and washers belong, and applies the constraints and orientation for you.
- **File attachments**: you can feed requirements, specifications and design standards into the assistant next to the model data.
- **Interactive tables**: answers come back as tables you can sort, filter and export.
- **AI renderings**: photorealistic concept images from the model, driven by a text prompt.

This builds on Creo 13, which shipped in June with a [chat assistant for guidance and troubleshooting](https://www.ptc.com/en/news/2026/ptc-brings-ai-powered-guidance-to-the-design-environment-with-creo-13). In August DEVELOP3D [described PTC's three steps](https://develop3d.com/cad/creo-ai-ptc-advances-its-roadmap/), Advise, Assist and Automate, with the model-reading "Assist" in beta and an "Automate" step that proposes model changes in a sandbox still at alpha. Creo 2027 is the "Assist" step arriving in the product line.

Two cautions. First, neither PTC's release, nor [ENGtechnica's report](https://engtechnica.com/ptc-adds-ai-design-assistance-to-creo-agents-to-onshape/), nor Japanese trade site [MONOist](https://monoist.itmedia.co.jp/mn/articles/2612/03/news012.html) gives a release date for these features. Treat them as announced, not shipped. Second, nothing in the list creates a part from a description or produces a drawing. Fastener placement is the only item that does modelling work for you, and it is a narrow, well-chosen one: hardware placement is repetitive, rule-based and easy to check.

## Onshape Agents: custom features, not parts

On the Onshape side, PTC introduced Onshape Agents that work under permission controls and keep an audit trail. According to the same [PTC announcement](https://www.ptc.com/en/news/2026/ptc-advances-the-future-of-ai-driven-product-design-at-ptc-next), they build and test custom features, automate import and export, and edit properties from plain-language instructions. PTC also announced new MCP servers for metadata, import and export, drawings and rendering, plus an AI tool that replicates annotations across similar drawing geometry.

The geometry route in Onshape still runs through FeatureScript. Onshape's own [guide to the FeatureScript MCP Server](https://www.onshape.com/en/blog/get-started-featurescript-mcp-server) explains that an assistant such as Claude or ChatGPT writes FeatureScript straight into a document, checks errors and looks at the geometry it made. It sits in Onshape Labs, the opt-in early-access program, and Onshape itself advises reviewing the output like a new colleague's first draft. That is the same pattern we described for [SolidCraft](/contenders/solidcraft/): the agent drives a real kernel, so its quality depends on the agent.

Our tracker does not score Creo or Onshape as contenders, because they are the systems being replaced. We have updated the Creo text in the incumbents box: it now reads the model and places fasteners, but it still does not model for you.

## Leo AI enters the tracker at 7 points

This week's new-contender check turned up [Leo AI](/contenders/leo-ai/). Leo started as an engineering assistant that searched PDM vaults and answered design questions; a year ago Machine Design [reported](https://machinedesign.com/automation-iiot/article/55330891/leo-ai-leo-ai-how-cad-aware-ai-is-changing-mechanical-design-and-engineering-workflows) that generating assemblies was still a long-term goal. Its [current FAQ](https://www.getleo.ai/faq), updated in October, now says much more:

- It generates parts and assemblies from text, images and drawings.
- It rebuilds models natively in SolidWorks, Creo, Inventor and Onshape as a solid with an editable feature tree.
- It produces dimensioned 2D drawings with GD&T and tolerances from your 3D model.
- Its add-in sees the open model and edits it in place, with integration depth that varies by CAD system.

Scored by our usual rules, that gives Yes for the feature tree and drawings, because both are documented, and Partly for part creation, assemblies and existing CAD. Part creation is only Partly because access is by demo, with no free trial, and we found no independent test. Assemblies are Partly because mates are not documented. The total is 7 of 12, one point ahead of [Zoo](/contenders/zoo/) and [Autodesk Fusion AI](/contenders/autodesk-fusion-ai/).

Be clear about what that number means. Zoo's Create score rests on independent tests, the most recent [by Haizol in November](https://www.haizol.com/blog/best-text-to-cad-ai-tools), where Zoo passed three of three dimensioned parts. Leo's score rests on its own documentation. If a test shows the feature tree or drawings fall short, the score drops.

One smaller update: Fusion's [November release](https://www.autodesk.com/products/fusion-360/blog/november-2026-product-update-whats-new/) taught AutoTimeline to recognise lofts, shells, patterns, mirrors and spline sweeps on imported parts. Autodesk still calls it a Technology Preview for Design Extension customers, so Fusion stays at Partly for existing CAD.

## What this means in practice

- **Creo users**: plan for Creo 2027's fastener placement and sketch constraints when PTC confirms dates, and test fastener placement on a real assembly with your own hardware library before you count on it. Don't expect part generation in this release. Our [Creo alternative page](/ai-alternative-to-creo/) keeps the wider picture.
- **Onshape users**: if you write custom features, opting into Onshape Labs and trying the FeatureScript MCP Server is a low-risk experiment. Check every generated feature by hand.
- **If Leo AI interests you**: ask the demo to run on your own part, not theirs. Ask for a part from a dimensioned sketch, change one dimension in the feature tree, and generate a drawing from it. That one session checks three of the cells we gave it on paper.
- **Everyone**: the gap is still the same. No tool has shown, in an independent test, correct parts, an editable tree, constrained assemblies and shop-ready drawings together.
