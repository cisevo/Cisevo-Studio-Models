<p align="center"><img src="assets/banner.png" alt="Cisevo Studio" width="100%"></p>

# Cisevo Studio — Models

Model files for **[Cisevo Studio](https://cisevo.com)**, the Windows app for background removal and passport / ID photos.

> **You don't need to download anything here by hand.** Open Cisevo Studio → **Models**, and click **Download** on any model. The app fetches the files from the [latest release](https://github.com/cisevo/Cisevo-Studio-Models/releases/latest) and checks each one against its SHA-256 before use. Downloads resume if the connection drops.

## What's here

- **30 background-removal models** plus 2 helper models, **10.0 GB** in total, all in release [`v1.0.0`](https://github.com/cisevo/Cisevo-Studio-Models/releases/tag/v1.0.0)
- `SHA256SUMS.txt`: the checksum of every file
- Speeds are photos per minute on a 6-core Intel i5-12400F with **no graphics card**. Accuracy is measured on 100 public portraits with known masks.

| Model | Group | Photos / min | Accuracy | Licence | Size | Files |
|---|---|---:|---|---|---:|---|
| BiRefNet-dynamic-512 | Recommended | 43 | Excellent | MIT | 446 MB | `birefnet_dynamic_512.xml`<br>`birefnet_dynamic_512.bin` |
| BiRefNet-dynamic-384 | Recommended | 88 | Very good | MIT | 445 MB | `birefnet_dynamic_384.xml`<br>`birefnet_dynamic_384.bin` |
| BiRefNet-matting | Most accurate | 8 | Excellent | MIT | 455 MB | `birefnet_matting.xml`<br>`birefnet_matting.bin` |
| BiRefNet-dynamic | Most accurate | 7 | Excellent | MIT | 470 MB | `birefnet_dynamic.xml`<br>`birefnet_dynamic.bin` |
| BiRefNet-512 | Most accurate | 25 | Excellent | MIT | 454 MB | `birefnet_512.xml`<br>`birefnet_512.bin` |
| FeyNobg | Most accurate | 7 | Excellent | Apache-2.0 | 1,063 MB | `feynobg.onnx` |
| Lucida | Most accurate | 10 | Very good | MIT | 454 MB | `lucida.xml`<br>`lucida.bin` |
| BiRefNet-dynamic-640 | Most accurate | 22 | Not rated | MIT | 446 MB | `birefnet_dynamic_640.xml`<br>`birefnet_dynamic_640.bin` |
| BiRefNet-dynamic-768 | Most accurate | 17 | Not rated | MIT | 445 MB | `birefnet_dynamic_768.xml`<br>`birefnet_dynamic_768.bin` |
| MVANet | Most accurate | 13 | Good | MIT | 402 MB | `mvanet.onnx` |
| withoutBG-matting | Fastest | 76 | Very good | Apache-2.0 + Meta DINOv3 licence | 218 MB | `withoutbg-open-weights-backbone.xml`<br>`withoutbg-open-weights-backbone.bin`<br>`withoutbg-open-weights.xml`<br>`withoutbg-open-weights.bin`<br>`withoutbg-open-weights.onnx.json` |
| withoutBG-int8 | Fastest | 86 | Very good | Apache-2.0 + Meta DINOv3 licence | 113 MB | `withoutbg-open-weights-backbone_int8.xml`<br>`withoutbg-open-weights-backbone_int8.bin`<br>`withoutbg-open-weights_int8.xml`<br>`withoutbg-open-weights_int8.bin`<br>`withoutbg-open-weights.onnx.json` |
| PP-Matting (Baidu) | Fastest | 98 | Good | Apache-2.0 | 94 MB | `ppmatting1.onnx` |
| BiRefNet-lite-512 | Fastest | 61 | Very good | MIT | 96 MB | `birefnet_lite_512.xml`<br>`birefnet_lite_512.bin` |
| BSHM (Alibaba) | Fastest | 136 | Fair | Apache-2.0 | 64 MB | `bshm.onnx` |
| PP-MattingV2 (Baidu) | Fastest | 667 | Good | Apache-2.0 | 34 MB | `ppmatting2.onnx` |
| BEN3-512 | Other | 68 | Fair | MIT + Meta DINOv3 licence | 207 MB | `ben3_512.xml`<br>`ben3_512.bin` |
| BEN3-768 | Other | 18 | Not rated | MIT + Meta DINOv3 licence | 413 MB | `ben3_768.onnx` |
| BEN3-1024 | Other | 9 | Not rated | MIT + Meta DINOv3 licence | 412 MB | `ben3.onnx` |
| BEN2 | Other | 8 | Not rated | MIT | 213 MB | `ben2.onnx` |
| BiRefNet-general | Other | 7 | Not rated | MIT | 990 MB | `birefnet-general.onnx` |
| BiRefNet-portrait | Other | 5 | Not rated | MIT | 928 MB | `birefnet_portrait.onnx` |
| BiRefNet-lite-1024 | Other | 10 | Not rated | MIT | 214 MB | `birefnet_lite_1024.onnx` |
| BiRefNet-V2-lite | Other | 13 | Not rated | MIT + Meta DINOv3 licence | 137 MB | `birefnet_v2_lite.onnx` |
| InSPyReNet | Other | 10 | Not rated | MIT | 357 MB | `inspyrenet.onnx` |
| IS-Net | Other | 75 | Poor | Apache-2.0 | 170 MB | `isnet.onnx` |
| ORMBG | Other | 74 | Not rated | Apache-2.0 | 168 MB | `ormbg.onnx` |
| U2Net-human | Other | 231 | Poor | Apache-2.0 | 168 MB | `u2net_human.onnx` |
| Catrex | Other | 750 | Not rated | Apache-2.0 | 18 MB | `catrex.onnx` |
| Hivision (China ID) | Other | 545 | Poor | Apache-2.0 | 25 MB | `hivision.onnx` |
| Face models | Helper: Face detection and landmarks (ID photos) | — | — | see original project | 13 MB | `yunet.onnx`<br>`peppa_wutz.onnx` |
| Face restore | Helper: Face restoration for blurry or old photos | — | — | see original project | 143 MB | `restoreformer_plus_plus.xml`<br>`restoreformer_plus_plus.bin` |

## Offline install (no internet on the PC)

1. Download the files you need from the release on another PC.
2. Put them in a `.zip` (no folders inside), copy it over, and use **Models → Import pack** in the app. Every file is checked before it is used.

## Licences

Each model is the work of its original authors and keeps **its own licence**, shown above and on the app's Models page. Only models that are **free for commercial use** are hosted here; models that need the author's permission or a paid licence are not included.

The Cisevo Studio app itself is proprietary software © Cisevo. This repository only distributes the model files.
