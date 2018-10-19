This wiki page contains information about the analysis of activations of a pre-trained ALP-ResNet.

### Overview

| # | Name | Shape | Size | Description |
| ---:| --- | ---:| ---:| --- |
| 1 | `act1_input` | 64x64x3 | 12,288 | Input images |
| 2 | `act2_first_conv` | 16x16x64 | 16,384 |  |
| 3 | `act3_block1` | 8x8x256 | 16,384 |  |
| 4 | `act4_block2` | 4x4x512 | 8,192 |  |
| 5 | `act5_block3` | 2x2x1024 | 4,096 |  |
| 6 | `act6_block4` | 2x2x2048 | 8,192 |  |
| 7 | `act7_norm` | 2x2x2048 | 8,192 |  |
| 8 | `act8_pool` | 200 |  | Logits |


### Compression Effects

Compression of the activations after layer `xxx` (1) disabled, (2) with a random matrix, (3) a matrix computed using PCA. The PCA was computed on the training data.

| Preceeding layer | Axis | Matrix shape | Mode | Validation accuracy [%] |
| --- | --- | ---:| --- | ---:|
| - | - | - | (1) | _72.04_ |
| `act2_first_conv` | Channels | 64x64 | (2) | _72.04_ |
| `act2_first_conv` | Channels | 64x63 | (2) | 72.60 |
| `act2_first_conv` | Channels | 64x62 | (2) | 61.68 |
| `act2_first_conv` | Channels | 64x61 | (2) | 61.72 |
| `act2_first_conv` | Channels | 64x64 | (3) | _72.04_ |
| `act2_first_conv` | Channels | 64x63 | (3) | 60.88 |
| `act5_block3` | All | 4096x4096 | (3) | _72.04_ |
| `act5_block3` | All | 4096x3968 | (3) | ~~71.54~~ 71.65 |
| `act5_block3` | All | 4096x3840 | (3) | ~~70.71~~ 71.47 |
| `act5_block3` | All | 4096x3584 | (3) | ~~68.72~~ 70.00 |
| `act5_block3` | All | 4096x3328 | (3) | 67.64 |
| `act5_block3` | All | 4096x3072 | (3) | 65.87 |
| `act5_block3` | All | 4096x2048 | (3) | ~~47.40~~ 46.60 |
| `act5_block3` | All | 4096x1024 | (3) | 7.12 |
| `act4_block2` | All | 8192x7680 | (3) | 70.08 |
| `act4_block2` | All | 8192x7168 | (3) | 67.23 |
| `act4_block2` | All | 8192x4096 | (3) | 21.51 |
| `act4_block2` | All | 8192x2048 | (3) | 2.31 |
| `act4_block2` | All | 8192x1024 | (3) | 0.75 |


Explanations: Italic accuracies are expected to match the baseline (1).

![image](https://user-images.githubusercontent.com/6556307/47239695-5235da80-d3e6-11e8-8f20-69d3296362df.png)  
_Fig.: Plot of the table above. As can be seen, the earlier layer (closer to the input) is more sensitive to PCA compression._
