# Detecting Cup Shaking During a Pour

A robot watching a pour needs to notice when the receiving cup shakes while the hand and liquid stream are already moving. We turned a failure case from **TimeBlind** into a supervised video classification task: given a clip, predict whether the receiving vessel shakes. The same kind of motion cue could help a robot decide when to pause a pour or check whether a part has slipped during a lift. [Li et al., *TimeBlind*, Figure 1](https://aclanthology.org/2026.emnlp-main.1923/)

## Model and results

The notebook samples 64 frames per clip and uses a frozen ImageNet-pretrained ResNet-18 through `layer3` to keep a spatial feature grid. A learned projection reduces the features from 256 to 64 channels. The model stacks these appearance features with their absolute differences across adjacent frames and feeds them to two 3D convolutional layers. Global mean and max pooling feed a linear classifier that produces one shaking score per clip.

| Final run | Result |
| --- | --- |
| Retained clips | 287 across 9 folders representing 8 distinct pouring and shaking combinations |
| Train / validation / test | 199 / 29 / 59 clips |
| Test accuracy | 94.9% (56/59) |
| Shaking recall | 30/30, including 20/20 during pours |
| False alarms | 3/29 still clips, all during pours into a steady vessel (2 slow, 1 fast) |

The reported split keeps variants of each source recording together. Takes from the same filming session may appear across splits, so the result measures held-out clips under this protocol. The earlier motion-only experiment used a different split, which prevents a controlled comparison of the two architectures.

## Run in Google Colab

1. Open the [notebook with saved results](cv_shaking_resnet3dcnn.ipynb) to inspect the reported run. To rerun it, [open it in Colab](https://colab.research.google.com/github/hibaa8/cv-cup-shaking/blob/main/cv_shaking_resnet3dcnn.ipynb), then select a GPU under **Runtime → Change runtime type**.
2. Get access to the original project videos separately. Mount Google Drive in the **Mount Google Drive** cell and set `DATA_ROOT` to the folder containing the nine condition folders. The notebook's default path ends with a space after `Cv project data`. A different local folder name is fine if you update the path. The notebook expects the original 312 files and removes 25 audited duplicates to reach 287 clips.
3. Select **Runtime → Run all**. The notebook caches ResNet features, trains the classifier, selects the checkpoint with the lowest validation loss, and evaluates the held-out test clips. The **Evaluate the held out test clips** cell prints the accuracy, F1 score, and confusion matrix. The later cells save the figures and show example predictions. The optional video previews use `ffmpeg`.

Use the original folder contents and filenames to reproduce the published split. Adding a `sessions.csv` file switches the notebook to an evaluation that holds out entire filming sessions.
