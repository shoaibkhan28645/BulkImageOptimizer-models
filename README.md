# Bulk Image Optimizer — AI model mirror

Unmodified copies of the open-licensed AI models that the Bulk Image Optimizer
Windows app downloads on demand. The files are attached to the
[`models-v1` release](https://github.com/shoaibkhan28645/BulkImageOptimizer-models/releases/tag/models-v1). The app tries
this mirror first, then the original host, and accepts a file only if its size
and SHA-256 match the values below.

This repository contains no application code.

## Models and licences

| Pack | Model | Authors | Licence | Original project | Licence text |
|---|---|---|---|---|---|
| cutout | IS-Net general use (isnet-general-use) | Xuebin Qin et al.; ONNX export by rembg | Apache-2.0 (weights), MIT (rembg export) | https://github.com/xuebinqin/DIS | [DIS-LICENSE.md](LICENSES/DIS-LICENSE.md), [rembg-LICENSE.txt](LICENSES/rembg-LICENSE.txt) |
| upscale | 4xRealWebPhoto v4 (DAT2) | Philip Hofmann | CC BY 4.0 | https://huggingface.co/Phips/4xRealWebPhoto_v4_dat2 | [CC-BY-4.0.txt](LICENSES/CC-BY-4.0.txt) |
| eraser | LaMa (big-lama), ONNX | Roman Suvorov et al.; ONNX export by Carve | Apache-2.0 | https://github.com/advimman/lama | [LaMa-LICENSE.txt](LICENSES/LaMa-LICENSE.txt) |
| captions | Florence-2 base (fine-tuned), quantized ONNX | Microsoft; ONNX export by onnx-community | MIT | https://huggingface.co/microsoft/Florence-2-base-ft | [Florence-2-LICENSE.txt](LICENSES/Florence-2-LICENSE.txt) |
| colorize | DeOldify (artistic), ONNX | Jason Antic; ONNX export by FaceFusion | MIT | https://github.com/jantic/DeOldify | [DeOldify-LICENSE.txt](LICENSES/DeOldify-LICENSE.txt) |
| faces | GFPGAN v1.4 (ONNX) + YuNet face detector | Tencent ARC; OpenCV Zoo; ONNX export by FaceFusion | Apache-2.0 (GFPGAN), MIT (YuNet) | https://github.com/TencentARC/GFPGAN | [GFPGAN-LICENSE.txt](LICENSES/GFPGAN-LICENSE.txt), [YuNet-LICENSE.txt](LICENSES/YuNet-LICENSE.txt) |

All rights in the models belong to their authors. They are redistributed here
unmodified under the licences above.

## Files

| Asset | Pack | Size | SHA-256 | Original download |
|---|---|---|---|---|
| `florence-config.json` | captions | 0.0 MB | `d90c22ed72eb55291f183fcd9b98ebd3bd3d92bfcffb6c7f6e1606085e793525` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/config.json |
| `florence-generation_config.json` | captions | 0.0 MB | `7b8eb17bbd6cf8a07f619ad83ae03881eff05b6b9237bab89005b40e77783c29` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/generation_config.json?download=true |
| `florence-preprocessor_config.json` | captions | 0.0 MB | `c892857e34a7082284983a7717717d39c9bf7e574f1f41d80d4c918c97502efa` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/preprocessor_config.json |
| `florence-tokenizer.json` | captions | 2.3 MB | `d69dcdb2323e124ac4f800cb9863ddccea0d7bb11e16125e8df3bd60f2f8aeac` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/tokenizer.json |
| `florence-tokenizer_config.json` | captions | 0.2 MB | `d8e64607233cb53b619fb46664f6cad08176c26e0e8735b2d30d888364f19600` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/tokenizer_config.json |
| `florence-onnx-decoder_model_merged_quantized.onnx` | captions | 98.2 MB | `f22f52f980c33df0efa15932c2f3db6d9d3595ce6387eca938b8cfe23dc4c641` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/onnx/decoder_model_merged_quantized.onnx?raw=true |
| `florence-onnx-embed_tokens_quantized.onnx` | captions | 39.4 MB | `6b2258db1c8ee9b160576ccde3cd3814d83a2edaed0dd1c6ca9ff3c38fa62214` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/onnx/embed_tokens_quantized.onnx?download=true |
| `florence-onnx-encoder_model_quantized.onnx` | captions | 43.7 MB | `f4ad7a68f1fb875d3bcf735ea14a7021b7ba7e83baf7cf10289881b4ed6d9b85` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/onnx/encoder_model_quantized.onnx?download=true |
| `florence-onnx-vision_encoder_quantized.onnx` | captions | 93.7 MB | `3b79d54f23f666f731549db23cb070c35a979ce19cbd9720e90e67a78dc9768c` | https://huggingface.co/onnx-community/Florence-2-base-ft/resolve/e88a44eaf3791a35eae0c5a47b3dbcd36e67eb6f/onnx/vision_encoder_quantized.onnx?download=1 |
| `deoldify_artistic.onnx` | colorize | 255.0 MB | `9ac296cf05fecbdb604f50211f632b722402bc1f9a96ee5a8987b01c0c3c688f` | https://huggingface.co/facefusion/models-3.0.0/resolve/728b9659bd9691bf32cbf7f61af478d94b7ba81e/deoldify_artistic.onnx?download=true |
| `gfpgan_1.4.onnx` | faces | 340.3 MB | `accc4757b26bdb89b32b4d3500d4f79c9dff97c1dd7c7104bf9dcb95e3311385` | https://huggingface.co/facefusion/models-3.0.0/resolve/728b9659bd9691bf32cbf7f61af478d94b7ba81e/gfpgan_1.4.onnx?download=true |
| `yunet.onnx` | faces | 0.2 MB | `8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4` | https://huggingface.co/opencv/face_detection_yunet/resolve/3cc26e7f1014a5ee5d74a42acee58bafc9d0a310/face_detection_yunet_2023mar.onnx?download=true |
| `lama_fp32.onnx` | eraser | 208.0 MB | `1faef5301d78db7dda502fe59966957ec4b79dd64e16f03ed96913c7a4eb68d6` | https://huggingface.co/Carve/LaMa-ONNX/resolve/c3c0c9e468934d62e79c329e35d82dd09ff8c444/lama_fp32.onnx?download=true |
| `isnet-general-use.onnx` | cutout | 178.6 MB | `60920e99c45464f2ba57bee2ad08c919a52bbf852739e96947fbb4358c0d964a` | https://github.com/danielgatis/rembg/releases/download/v0.0.0/isnet-general-use.onnx?download=true |
| `upscale-realwebphoto-v4.onnx` | upscale | 48.8 MB | `a9a3a9099e0108b793556ed9cf2123a61a727bbc611dd8d93475f7144596589e` | https://huggingface.co/Phips/4xRealWebPhoto_v4_dat2/resolve/95e9cd50553951c27d86bafbdc1bc27ca8e750d2/4xRealWebPhoto_v4_fp32_opset17.onnx?download=true |
