Welcome to the ResNet38-Watershed wiki!
# On semantic segmentation
1. Starting point

* Model structure: ModelA1 + 2convs, using stride=2 as downsampling(3 times), from stage B5 use dilated conv layers.
* Weights: initialised from pre-trained cityscapes semantic weights provided by paper [Wider or Deeper](https://github.com/itijyou/ademxapp)
* Accuracy: 64.5%

2. Fine-tune on cityscape semantic dataset
