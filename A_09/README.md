# ece-5831-2026-assignments
# A_09

This folder contains the two notebooks for Assignment 09 on data augmentation, transfer learning, and text processing.

### Module_9_1.ipynb

Compares a CNN trained from scratch with a pretrained MobileNetV2 model on cat and dog images. To run the notebook, place the Canvas file `data_from_kaggle.zip` in `A_08` or `A_09`. Keras downloads the ImageNet weights on the first run.

* `DataAug` displays an original cat image and an original dog image with four augmented versions of each.
* `CatsDogsLimit` trains the CNN from scratch. `CatsDogsPre` trains a new classifier with the MobileNetV2 weights held fixed. Both models train for 10 epochs on the same 4,795 images.
* In the original run on 5,000 test images, the scratch CNN reached 64.68% accuracy and MobileNetV2 reached 97.18%. The notebook reports the accuracy from each run.

### Module_9_2.ipynb

The `TextProcess` class builds a vocabulary, encodes words as integer IDs, and decodes the IDs back into text. The notebook shows that `[2, 3, 10, 5]` decodes to `solar panels store energy`. It also tests unknown words, padding, and empty input.
