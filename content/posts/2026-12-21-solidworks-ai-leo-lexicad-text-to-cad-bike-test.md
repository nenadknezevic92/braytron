---
title: SOLIDWORKS' own AI joins the tracker, and a bike shows the limits of text-to-CAD
seoTitle: SOLIDWORKS AI (LEO) scored, LexiCAD and HappyCAD
description: LEO in SOLIDWORKS 2027 drafts drawings but won't design a part. New tools LexiCAD, HappyCAD and Bezier will, with visible limits.
date: 2026-12-21
tags: SOLIDWORKS, text to CAD, SolidCraft, tracker update
---

There are two ways to put AI into mechanical design. One is to let it do chores inside the CAD system you already own. The other is to describe a product and have the AI build it. This week gives a clear look at both. The AI in SOLIDWORKS 2027 is now documented well enough to score, and engineering.com asked two new text-to-CAD tools for a bicycle. The first approach is dull and usable. The second is exciting and still falls apart when you zoom in.

## SOLIDWORKS AI enters at 6 points

Dassault Systèmes published its [list of what's new in SOLIDWORKS AI R2027x](https://blogs.solidworks.com/products/solidworks/whats-new-in-solidworks-ai-r2027x-ga/) on 2 December, marked as general availability. Reseller GoEngineer followed last week with a frank [guide to what the AI is and isn't](https://www.goengineer.com/blog/ai-in-solidworks), updated for 2027. Together they are enough to add [SOLIDWORKS AI](/contenders/solidworks-ai/) to the tracker. The assistant is called LEO. It has nothing to do with [Leo AI](/contenders/leo-ai/), the third-party add-in we also track.

- **Drawings: Yes.** LEO [shows a drawing preview you refine in chat](https://blogs.solidworks.com/products/solidworks/whats-new-in-solidworks-ai-r2027x-ga/), adds hole tables, and can put flat patterns and exploded views on separate sheets.
- **Feature tree: Yes.** It [creates patterns, equations and global variables](https://www.goengineer.com/blog/whats-new-solidworks-2027-ai) from plain language, inside your normal SOLIDWORKS model. Bidirectional patterns and skipped instances are not available yet.
- **Existing CAD: Partly.** It can try to rebuild a single-body STEP or IGES file as an editable part. GoEngineer says [basic solids work best](https://www.goengineer.com/blog/ai-in-solidworks), while complex surfaces, sheet metal and weldments are harder.
- **Assemblies: Partly.** It [builds and reorganises assembly structures](https://www.goengineer.com/blog/whats-new-solidworks-2027-ai) and makes exploded views. We found no sign that it creates mates.
- **Create: No.** GoEngineer is explicit that this is [not a one-prompt design tool](https://www.goengineer.com/blog/ai-in-solidworks).

That is 6 of 12, level with [Zoo](/contenders/zoo/), [Autodesk Fusion AI](/contenders/autodesk-fusion-ai/), [Adam](/contenders/adam/) and, as of today, [SolidCraft](/contenders/solidcraft/). These are vendor and reseller descriptions, not independent tests.

Check the running cost too. LEO needs an internet connection, a 3DEXPERIENCE connection and [Blue Tokens](https://www.goengineer.com/blog/ai-in-solidworks). According to [OhMyCad's write-up of the September update](https://ohmycad.com/en/whats-new-in-solidworks-2026/), each licence gets 2,100 tokens once, they do not renew, and STEP conversion sits in the most expensive tier.

We rank eight contenders at most, so DraftAid, with 3 points, drops off the list. It only makes drawings, so it was never going to replace a whole CAD system.

## Two new tools try to build a bike

On 16 December engineering.com [tried LexiCAD and HappyCAD](https://www.engineering.com/a-smorgasbord-of-text-to-cad-agents-and-more-ai-for-engineers/), both launched in November. They work alike: you describe a part or assembly, the tool asks questions, and you get parametric geometry back, with 2D drawings as an option.

LexiCAD delivered only the frame of the bike, with a parts list and sliders for the parameters but no feature tree. HappyCAD, which is invite-only, attempted the whole bike. It looked reasonable from a distance, but up close many parts overlapped or did not connect. The author adds that more time and credits might have given better results.

LexiCAD is the one you can try now. Its site lists [moving assemblies, dimensioned drawings and STEP, DXF and PDF export](https://lexicad.com/), and [SourceForge's listing](https://sourceforge.net/software/product/LexiCAD/) shows prices from $10 with a free trial. By our rules it would score about 5, level with [Backflip](/contenders/backflip-ai/) at the bottom of the list. We are keeping it on the watchlist until someone tests those drawings.

The third newcomer is Bezier, from Stockholm-based Encube, launched on 15 December. DEVELOP3D reports that it [builds a parametric model from a prompt, sketch or drawing](https://develop3d.com/ai/encube-bezier-ai-launches-to-spot-design-issues-before-production/) and checks tolerances and datums. Its site claims [whole products with mates, clearances and motion](https://bezier.build/), which is the column where every contender is weak. But it offers demos rather than open sign-up, publishes no benchmarks, and does not say that it produces drawings. It has no confirmed Yes from us yet, so it stays on the watchlist too.

## Simple parts are no longer the test

One more result explains why a bike is a better question than a bracket. TechDraw AI [asked several AI models for an L-bracket, a flange and a keyed shaft](https://techdrawai.com/blog/best-ai-for-solidworks) and compared 63 STEP files with reference models. Gemini 4 Neon got 18 of 18 right and Claude Opus 5.5 got 12 of 12, while Gemini 4 Argon managed 4 of 12. TechDraw AI sells one of the tools it tested, so read this as a vendor's test. It also did not test LEO, MecAgent, Leo AI or Zoo.

Still, the pattern fits: for simple dimensioned parts, the best general models are already good. The hard part is many components that have to fit together.

## SolidCraft gets drawings, MecAgent gets NX

- **SolidCraft moves from 5 to 6 points.** Its [roadmap](https://github.com/tangency-labs/solidcraft/blob/main/ROADMAP.md) now lists drawing sheets with section views, dimensions and title blocks among the things that work. They first appeared as an [off-by-default preview](https://github.com/tangency-labs/solidcraft/releases/tag/v0.45.0-rc.1) on 18 November. We score them Partly, because an [unofficial guide checked on 19 December](https://solidcraft.tools/solidcraft-review) still sees no finished production drawing package.
- **MecAgent now supports NX.** That came in [version 2.19 on 14 December](https://mecagent.com/release). A correction as well: we wrote last week that nothing had been released since 23 November, but version 2.18 came out on 1 December. The score of [MecAgent](/contenders/mecagent/) stays at 7.
- **Leo AI keeps its 7 points**, with a clearer assembly note. In March its CEO said [mates still had to be closed by hand](https://www.engineering.com/leo-ai-can-now-generate-full-cad-assemblies/). We found nothing newer that says otherwise.

## What this means in practice

- **SOLIDWORKS users**: spend your included tokens on drawings first. Take a released part with a drawing you trust, let LEO draft it again and count the dimensions you have to fix. Try STEP conversion on one simple turned or milled part, not on a casting.
- **Creo users**: nothing here replaces your seat. See the [Creo page](/ai-alternative-to-creo/) for the full picture.
- **AutoCAD users**: AI drawings still start from a 3D model, as our [AutoCAD page](/ai-alternative-to-autocad/) explains.
- **Anyone testing text-to-CAD**: skip the bracket. Ask for a small assembly of five or six parts, open the STEP file and run an interference check. Overlapping parts are easy to miss on screen and easy to find that way.
