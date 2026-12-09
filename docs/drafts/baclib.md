---
date: 2026-12-07
slug: import-baclib
title: import baclib
description: Or "why BioPython has to die".
categories:
  - Opinion
tags:
  - Bioinformatics
  - Data analytics
---

Yeah, yeah ok - this whole post is a thinly veiled marketing ploy, sike.

Really though, whilst there are some very fast

`baclib` (formerly `stantlib`) has been something I'd been working on in the background for most of my time in bioinformatics. This was mostly driven by the aforementioned performance issues with BioPython and the resulting frustrations, but also because I wanted to understand .

Something about sticking to bacteria because it's more manageable in memory, and it's what I know.

I also believe that if you structure data in more intelligent ways, it's much easier to understand because of its emergent properties. E.g. most of the time we think about genomes as a deeply nested hierarchy of replicon records, containing feature records, containing location records - all with optional, non-standard metadata. How is this going to help me to compare two genomes? Whilst we could simply compare all the replicon sequences of one genome to another, the result is exactly that - a _sequence_ comparison, not a _genome_ comparison.

Instead, let's imagine a genome as a graph, where features are nodes and their relative context to other features are the edges.
