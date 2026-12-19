# vanish-cam-models

Converted model files used by the **Vanish Cam** test builds. These are conversions of someone else's work, not the original release.

## Moebius (inpainting UNet), converted to Core ML

- **Model:** Moebius, from the HUST Vision Lab. Official source: https://huggingface.co/hustvl/Moebius (variant `pretrained`, file `pretrained/diffusion_pytorch_model.bin`). Code: https://github.com/hustvl/Moebius. Paper: https://arxiv.org/abs/2606.19195
- **Licence:** HUSTVL License 1.0 (text in `LICENSE-HUSTVL-1.0.txt`). Section 2 allows converted Covered Weights to be distributed with proprietary software; section 4(e) asks that the model name (Moebius) and its official source URL (above) are given in readable documentation. This page is that documentation.
- **What was done:** the 226-million-weight UNet was traced with PyTorch 2.2.2 and converted with coremltools 9.0 to an ML Program (iOS 16 format), then its weights were compressed to 6-bit (k-means palettization). Nothing was retrained or fine-tuned. The model's own VAE (the frozen SDXL VAE, MIT, from https://huggingface.co/hustvl/PixelHacker) is not included.
- **Inputs:** `x` (2, 9, 64, 64) float32 = noisy latent (4) + mask (1) + masked-image latent (4); `t` (1,) float32 timestep; `ids` (2, 10) int32. **Output:** `eps` (2, 4, 64, 64).
- **Quality check:** on the Mac, the fp16 Core ML version matches PyTorch to 0.16 percent mean difference; the 6-bit version differs from fp16 by about 2.6 percent on one step of random input, and through a full 20-step fill it is slightly softer than the full-size model.
- **File:** `MoebiusUNet-6bit-ios16.mlpackage.zip`, 167,935,686 bytes, SHA-256 `1c71accdeebb7719d1481a176621d6309d881b60d67ba8839c7fedbfdfa63086` (in the release assets, not in git).

### The same package as three loose files (for a phone, which cannot unzip a folder)

Put them back as `MoebiusUNet.mlpackage/Manifest.json`, `MoebiusUNet.mlpackage/Data/com.apple.CoreML/model.mlmodel` and `MoebiusUNet.mlpackage/Data/com.apple.CoreML/weights/weight.bin`.

| Release file | Bytes | SHA-256 |
|---|---|---|
| `Manifest.json` | 617 | `193f81b55f1963382aac8015136f1ff2773c68389bd9e1802d8d672d7ff852eb` |
| `model.mlmodel` | 1,169,337 | `75f9170805e1b2dab96ffd2828917ae996cbbd8d763df40eea0e7a8aed946c5a` |
| `weight.bin` | 170,109,376 | `7afc66b428503b9a3a8f8719f95eed8679d5c745fc05b90b2d87522c4567d30d` |

### Version 0.2: 8-bit weights (closer to the original)

The same UNet with 8-bit weights, one scale per channel (`linear_quantize_weights`, symmetric), 16-bit maths, float32 output. Against the full 32-bit model on a made-up input it drifts 0.9, 1.5 and 4.0 percent at steps t=981, 501 and 21; the 6-bit file above drifts 3.5, 6.5 and 20 percent. Release `v0.2-moebius-8bit`, three loose files, put back together the same way:

| Release file | Bytes | SHA-256 |
|---|---|---|
| `Manifest.json` | 617 | `606ad78917ce07b64b7d8114f41b0f5de614bedf598257f41fd067b5aacd461f` |
| `model.mlmodel` | 1,191,313 | `0bad92dfb336eaa3aa941bfef86f6123e49eea52be2e7f3d88f7ce24a0038ed4` |
| `weight.bin` | 227,060,864 | `8e6d7260c87cf8feefaa13409be6e74e6bef389be98d3f9fc1375181f7a12f4a` |

No rights are claimed in the models. They are the work of their authors. Use is subject to the licence above. The Vanish Cam app downloads this file only in its test builds, to measure speed on a phone.
