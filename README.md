# Detecting Cup Shaking During a Pour

Can a video model tell whether the receiving cup is shaking while the pouring hand and liquid are already moving? This project was inspired by a pair of coffee-pouring clips in *TimeBlind*. The clips look similar, but the cup shakes in only one of them. TimeBlind uses pairs like these to test whether video-language models can recognize what changes over time. We filmed our own clips to study that one motion cue under several pouring and shaking conditions. [TimeBlind paper (Li et al., EMNLP 2026)](https://aclanthology.org/2026.emnlp-main.1923/)

## Why it matters

A robot could use a wobble as a cue to pause a pour before a spill. The same perception problem comes up when a box slips during a lift or a part shifts during assembly. In each case, the robot needs to pick out a small change in the object it cares about amid other motion.

## What we found

We filmed **287 clips across nine conditions** and trained a small 3D CNN on per-frame ResNet18 features and differences between neighboring frames. The model classified **56 of 59 test clips correctly (94.9%)**, detecting all **30 shaking clips**. All three errors were false alarms during pours. A follow-up on entirely new filming sessions would test how well the result generalizes.

The [project notebook](cv_shaking_resnet3dcnn.ipynb) includes the implementation, saved training logs, test results, and example predictions.
