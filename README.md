# Detecting Cup Shaking During a Pour

## Motivation

Robots need to tell **which object is moving, when its motion changes, and how it changes**, even while other things are moving in the same camera view. During a pour, the pouring hand and liquid are already moving. The robot needs to notice when the receiving cup itself starts to wobble.

> “Models often misjudge relative dynamics (e.g., accelerating vs. decelerating)”
>
> [Li et al., *TimeBlind*, Introduction](https://aclanthology.org/2026.emnlp-main.1923.pdf#page=1)

TimeBlind tests this ability with visually similar video pairs that differ in how events unfold. In Figure 1, **GPT-5 and Gemini 3 Pro both failed to distinguish a cup shaking during a pour from a cup held still**. Across the benchmark at 1 frame per second, GPT-5 scored **46.3%** and Gemini 3 Pro **48.2%** on instance accuracy, which requires getting both clips right. Humans scored **98.2%**. [TimeBlind, Figure 1 and Section 5.1](https://aclanthology.org/2026.emnlp-main.1923/)

## Results

Inspired by that failure case, we recorded **287 clips across nine conditions** and trained a 3D CNN on ResNet18 features and their frame-to-frame changes. On our held-out split, the model got **56 of 59 clips right (94.9%)**. It detected all **30 shaking clips** and raised three false alarms during pours. [Notebook with saved outputs](cv_shaking_resnet3dcnn.ipynb)

## Application

A robot could use a wobble as a cue to pause a pour before a spill. The same kind of motion perception could help it notice a box slipping during a lift or a part shifting during assembly.
