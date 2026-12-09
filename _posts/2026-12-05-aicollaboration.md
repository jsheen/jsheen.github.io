---
layout: post
category: biotech
title: "Developing projects and thoughts about AI in biology"
date: 2026-12-05 09:00:00 -0500
tags: [causal-inference, biotech]
---

## Developing projects
Recently, I've become more interested in the interface between AI and biology. 
Biotechnology pipelines for phase III drug discovery trials (e.g. Roche's enicepatide for diabetes) can be made more robust. Here, I'm showing a pipeline I built,<sup>[1](#ref-1)</sup> that considers the safe deployment of artificial intelligence technologies in the clinical development pipeline.

This repository has an optional module to check for potential spillover in the clinical development pipeline that can artificially narrow confidence intervals. This stems from my background in infectious diseases where interference is normally a given, but is not as relevant for individual level drugs. It's a niche double check.

Aside: one can still imagine strong between individual structure such as families that can bias estimates even under current regulatory guidelines as well. I suppose we always do the absolute best we can do at current moments, e.g. recent analyses have found that per-protocol estimates can be valid and may even be preferable to intention-to-treat effects.<sup>[2](#ref-2)</sup>

And file under Dept. of far-flung idea(l)s: integration of biological and machine learning priors such as computer vision into the clinical trial pipeline through digital twins to improve translational medicine.<sup>[3](#ref-3),[4](#ref-4)</sup>

## Thoughts
File under Dept. of statistical learning from Po-Ling Loh.<sup>[5](#ref-5)</sup>

I feel that there may be an emerging 'meta' level of scientific inquiry. When artificial intelligence can begin to be utilized and trusted for specific tasks, the human task may become visualizing how disparate research questions and techniques can be combined into one. For example, current precision medicine models utilize deep learning networks that try to optimize accurate prediction, but don't seem to consider target-trial emulation, immortal time bias, etc. during development, I suppose due to boundaries between disciplines. Artificial intelligence may make it more possible to thus combine these methodologies into a single pipeline that can (hopefully) lead to increased understanding of disease and clinical outcomes. I also wonder whether for real-world disciplines reinforcement learning could be used to try to improve out of sample performance of machine learning prediction models agnostic to anything we hand engineer, in the same way Lean verification have been used to improve mathematical foundation models.

## References
1. <span id="ref-1"></span>[J. Sheen. StatLoop. GitHub repository.](https://github.com/jsheen/StatLoop)
2. <span id="ref-2"></span>[Eleanor J Murray and Miguel A Hernán. Adherence adjustment in the Coronary Drug Project: A call for better per-protocol effect estimates in randomized trials. *Clinical Trials*, 13(4):372–378, 2016.](https://pmc.ncbi.nlm.nih.gov/articles/PMC4942353/)
3. <span id="ref-3"></span>[J. Sheen. DoubleVision. GitHub repository.](https://github.com/jsheen/DoubleVision/)
4. <span id="ref-4"></span>[Nikita Makarov, Maria Bordukova, Lena Voith von Voithenberg, et al. TwinWeaver: An LLM-based foundation model framework for pan-cancer digital twins. *arXiv:2601.20906*, 2026.](https://arxiv.org/html/2601.20906v1)
5. <span id="ref-5"></span>[Po-Ling Loh, AI and the future of Learning Theory Mentorship Workshop, 2026.](https://www.youtube.com/watch?v=f0VnRi-jNAk)