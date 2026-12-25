---
title: MecAgent joins the tracker, Siemens puts agents in NX, and a new benchmark shows where AI CAD breaks
seoTitle: MecAgent, Siemens NX AI agents and CADAgentBench
description: MecAgent enters our tracker at 7 points, what Siemens Designcenter 2612 adds, and what CADAgentBench says about dense drawings.
date: 2026-12-14
tags: MecAgent, Siemens NX, benchmarks, tracker update
---

Three weeks in a row, the news has pointed the same way: the AI that matters to engineers is moving inside the CAD system they already pay for. Last week it was Creo and Onshape. This week Siemens shipped agents into Designcenter, the new name for NX and its related tools, and our new-contender check turned up MecAgent, an agent that works inside an open SolidWorks or Inventor session. A university benchmark published the same week is a useful reality check on both.

## MecAgent enters the tracker at 7 points

[MecAgent](/contenders/mecagent/) is not new, but it has not been on our tracker until now. DEVELOP3D [covered its version 2 in October](https://develop3d.com/cad/mecagent-targets-complex-cad-tasks-with-gpt-6-astra-powered-v2/). According to that report, the agent runs in a live SolidWorks session and handles text-to-CAD, image-to-CAD, CAD-to-drawing, drawing-to-CAD and STEP-to-SLDPRT conversion "with a reconstructed feature tree". It also adds parts to assemblies, writes macros and builds exploded views and BOMs. The showcase was a radio-controlled helicopter of about 56 parts, built over several hours of unattended running. DEVELOP3D also noted a free plan with a token allowance.

Since then the company's [release notes](https://mecagent.com/release) list steady updates: native Autodesk Inventor support in version 2.15 on 17 November, faster CAD-to-drawing jobs in 2.14, better reading of detail views on PDF drawings in 2.16, adjustable effort levels in 2.17 on 23 November, and background tasks in Inventor in 2.18 on 1 December. (Corrected on 25 December: an earlier version of this article said there had been no release after 23 November.)

Scored with the same rules as everyone else:

- **Feature tree: Yes.** The agent builds features in SolidWorks itself, so the result is an ordinary model with a tree you can edit.
- **Drawings: Yes.** CAD-to-drawing is a documented, shipping function. This is a vendor claim, the same basis on which [Leo AI](/contenders/leo-ai/) got its Yes.
- **Create, assemblies and existing CAD: Partly.** Part creation is shown only in vendor demos. Assemblies are documented, but mates are not mentioned. STEP conversion with a rebuilt feature tree is exactly what engineers want, but nobody has published a test of how well it holds up on real parts.

That gives 7 of 12 points, tying Leo AI for the top ranked score. The same caution applies as last week: [Zoo's](/contenders/zoo/) 6 points rest partly on independent tests, while MecAgent's and Leo's rest on their own documentation. If someone tests them and they fall short, the scores will drop.

## Siemens Designcenter 2612: agents that explain and check, plus an MCP door

Siemens [published the Designcenter 2612 release](https://blogs.sw.siemens.com/designcenter/designcenter-2612-release-design-without-limits/) on 3 December and counts more than 25 AI capabilities in it. The ones that matter for this tracker:

- **Design Agent** explains how a model was built, points out its key parameters and helps diagnose failed features. Useful when you inherit someone else's NX part.
- **Validation Agent** runs the right Check-Mate checks across parts, assemblies and drawings from a plain description of what you want validated.
- **AI-enabled Magnetic Snap** creates assembly constraints as components snap into place.
- **Designcenter MCP** lets a large language model drive Designcenter through its interface. Siemens says this can create and query designs in natural language and turn reference images into parametric 3D models.

A [Robotics and Automation News report](https://roboticsandautomationnews.com/2026/12/11/siemens-brings-industrial-ai-agents-into-designcenter-engineering-software/108551/) adds that Siemens claims automated 2D drawings from 3D can cut drawing preparation time by 60 to 80 percent, and that Solid Edge's agentic mode, which can handle multi-step tasks including drawing creation, is in an early access program. Siemens gave no availability dates for most of the other agents.

Read carefully, Siemens has done what PTC announced last week: the AI reads, explains, checks and places constraints, and an open MCP connection lets outside agents do the modelling. Siemens itself does not claim that its own assistant builds parts from a description.

A naming warning while we are here: Dassault Systèmes also calls its SOLIDWORKS assistant LEO. Its [feature list](https://www.solidworks.com/sites/default/filesd10/26docs08/Whats_New_SW_2027_AI.pdf) includes converting imported STEP or IGES geometry into editable native geometry and generating drawing views, dimensions and annotations from a described intent. It is a different product from Leo AI, the third-party add-in on our tracker. If you search for either one, check which company you are reading about.

## CADAgentBench: dense drawings are still the wall

The week's most useful reading for anyone evaluating these tools is a new preprint. As summarised by [Apollo Technical](https://www.apollotechnical.com/cadagentbench-ai-agents-mechanical-engineering/), CADAgentBench comes from a team led by Penn State and gives AI agents two kinds of task: rebuilding parts at true scale from dimensioned 2D drawings, and designing lightweight load-bearing parts within a 3D envelope. Agents write Python code to build the solids, and a rule-based checker grades the result.

The best general models scored around three quarters overall: Gemini 4 Argon at 75 percent and GPT-6.1 Sol at 73 percent, with Claude Opus 5.5 at 63 percent. Smaller models fell away fast. More telling than the ranking are the failure modes:

- Drawings with 50 or more dimensions made most agents drop sharply.
- Multi-section castings were solved by few or no agents.
- In design tasks, some agents trimmed material to pass the visible load cases and then failed the hidden ones.

That last one should worry anyone thinking of letting an agent "optimise" a part. The paper is a preprint and has not been peer reviewed, and it tests models through code-based CAD, not tools like MecAgent or Leo AI. But those products run on the same kind of models, so the same weak spots are likely to show up.

## What this means in practice

- **SolidWorks and Inventor users**: MecAgent's free plan makes it the cheapest of the in-CAD agents to try. Give it one of your own STEP files with a known history, convert it, and check whether the feature tree is something you would be willing to edit. That one test checks the cell that matters most.
- **NX users**: try the Design Agent on inherited parts first. Explaining a model is low risk and easy to check. Treat MCP-driven modelling as an experiment until you have checked results against your own drawings.
- **Anyone buying an AI CAD tool**: build your test from a real, dense drawing, not a bracket with five dimensions. CADAgentBench shows that is where agents fail, and vendor demos rarely go there.
- **Creo users**: nothing here changes the picture on our [Creo alternative page](/ai-alternative-to-creo/). The closest options still either sit inside another CAD system or have not been independently tested.
