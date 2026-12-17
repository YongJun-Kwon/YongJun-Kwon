# YongJun-Kwon

I work on computational physics and scientific software. Two questions guide the examples here. How much can we infer from a noisy measurement? How can we check the answer when we know the underlying signal?

## Physics in code

### [Recovering an image from two blurred observations](https://github.com/YongJun-Kwon/PyTorch-Optical-Reconstruction-Demo)

I use PyTorch to simulate two views of a test pattern at different focus settings. The reconstruction has to explain both views. Comparing the result with the original pattern shows whether it improves on simply averaging the images.

[View the synthetic comparison](https://github.com/YongJun-Kwon/PyTorch-Optical-Reconstruction-Demo/blob/main/docs/synthetic-comparison.png) · [Read the reconstruction code](https://github.com/YongJun-Kwon/PyTorch-Optical-Reconstruction-Demo/blob/main/reconstruct.py)

### [Selecting coincident events with ROOT and Python](https://github.com/YongJun-Kwon/ROOT-Timing-Cut-Demo)

A narrow timing window rejects accidental pairs but can also discard genuine coincidences. I scan the window width on simulated events and use the known labels to measure both effects.

[Explore the analysis](https://github.com/YongJun-Kwon/ROOT-Timing-Cut-Demo/blob/main/timing_demo.py) · [Run the example](https://github.com/YongJun-Kwon/ROOT-Timing-Cut-Demo#run)

## Physics in Lean 4

My [CKM matrix guide](https://github.com/YongJun-Kwon/physlib_galenhess/blob/ckm-api-map/Physlib/Particles/FlavorPhysics/CKMMatrix/API-map.md) connects ideas from flavor physics to their definitions and proofs in Physlib. It covers unitarity, phase conventions, and the standard parameterization, and flags statements that still need formalization.

## Tools for AI-assisted research

My repositories include two independent adaptations of [Sakana AI’s AI Scientist v3](https://github.com/SakanaAI/AI-Scientist-v3). The [Gemini edition](https://github.com/YongJun-Kwon/AI-Scientist-v3-Gemini/blob/main/MODIFICATIONS.md) adds Vertex AI authentication and Gemini defaults. The [Claude Code edition](https://github.com/YongJun-Kwon/AI-Scientist-v3-claude-20261205) uses Claude Code for experiments and writing, with Vertex AI for figure processing.
