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
| - | - | - | (1) | _72.04xx_ |
| `act2_first_conv` | Channels | 64x64 | (2) | _72.0400_ |
| `act2_first_conv` | Channels | 64x63 | (2) | 72.6000 |
| `act2_first_conv` | Channels | 64x62 | (2) | 61.6800 |
| `act2_first_conv` | Channels | 64x61 | (2) | 61.7200 |
| `act2_first_conv` | Channels | 64x64 | (3) | _72.0400_ |
| `act2_first_conv` | Channels | 64x63 | (3) | 60.8800 |
| `act5_block3` | All | 4096x4096 | (3) | _stalled_ |
| `act5_block3` | All | 4096x4000 | (3) | stalled |
| `act5_block3` | All | 4096x2048 | (3) | stalled |

Explanations: Italic accuracies are expected to match the baseline (1).