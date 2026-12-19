# raw_lut models

Model files that RAW LUT Commander downloads on first use. They are too large for the app's own repository.

## enhance-1

Real-ESRGAN x2plus and x4plus by Xintao Wang et al. ([xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)), exported to ONNX
(NCHW float 0 to 1 in and out, any height and width; even sides for x2) by the app's `scripts/convert_enhance_models.py --real`.
The weights are unchanged and remain under Real-ESRGAN's BSD 3-Clause licence (`LICENSE`).

| File | SHA-256 |
|---|---|
| `realesrgan_x2plus.onnx` | `d5fb208e5cf835f37c75b375434eedf82541f63d640d9400fc5446b21443ab4d` |
| `realesrgan_x4plus.onnx` | `62cfa9ab1f763c7837eaafede22f739d59b89dae128b6fae0da0cd2248c20f6e` |

## masks-1

The Subject and Sky masks of Local adjustments (the app's `server/ai_masks.py` and `server/mask_models.py`). Both take 1 x 3 x N x N float,
sRGB-encoded and normalised with ImageNet's mean and deviation, and give 1 x 1 x N x N.

- `subject_birefnet_lite_fp16.onnx`: BiRefNet-lite by Zheng Peng et al. ([ZhengPeng7/BiRefNet](https://github.com/ZhengPeng7/BiRefNet)), the
  half-precision ONNX export of [onnx-community/BiRefNet_lite-ONNX](https://huggingface.co/onnx-community/BiRefNet_lite-ONNX) as it is; N = 1024,
  logits out. MIT licence (`LICENSE-BiRefNet`).
- `sky_u2net_fp16.onnx`: the sky U^2-Net by xiongzhu666 ([Sky-Segmentation-and-Post-processing](https://github.com/xiongzhu666/Sky-Segmentation-and-Post-processing)),
  from [JianyuanWang/skyseg](https://huggingface.co/JianyuanWang/skyseg), converted to half precision with `onnxconverter-common`
  (`convert_float_to_float16(..., keep_io_types=True)`); N = 320, 0 to 1 out. MIT licence (`LICENSE-sky-segmentation`).

| File | SHA-256 |
|---|---|
| `subject_birefnet_lite_fp16.onnx` | `d39b897ceb16ae654c1731f3dba0cf9b368d9cae74b5a57459b455cc8bfec402` |
| `sky_u2net_fp16.onnx` | `74d87f4a69378a610a6be662f859c38cfbdfdd75ff74bbfc54842965ed6fc9f7` |

## masks-2

The Person mask of Local adjustments (the app's `server/ai_masks.py` and `server/mask_models.py`), taking and giving what `masks-1`'s subject model does.

- `person_birefnet_portrait_fp16.onnx`: BiRefNet trained on portraits (P3M-10k) by Zheng Peng et al. ([ZhengPeng7/BiRefNet-portrait](https://huggingface.co/ZhengPeng7/BiRefNet-portrait)),
  the half-precision ONNX export of [onnx-community/BiRefNet-portrait-ONNX](https://huggingface.co/onnx-community/BiRefNet-portrait-ONNX) as it is; N = 1024, logits out.
  MIT licence (`LICENSE-BiRefNet`).

| File | SHA-256 |
|---|---|
| `person_birefnet_portrait_fp16.onnx` | `4c05930c0b6f1418d02eb1de81c46fe37638ba54f5a93adeb5c674521db10110` |

## denoise-1

AI noise reduction (the app's `server/ai_denoise.py`): NAFNet width 32 trained on SIDD by Liangyu Chen et al. ([megvii-research/NAFNet](https://github.com/megvii-research/NAFNet)),
the half-precision ONNX export of [mlboydaisuke/NAFNet-SIDD-width32-OpenVINO](https://huggingface.co/mlboydaisuke/NAFNet-SIDD-width32-OpenVINO) as it is. 1 x 3 x 256 x 256
sRGB-curve codes (0 to 1) in and out. MIT licence (`LICENSE-NAFNet`).

| File | SHA-256 |
|---|---|
| `nafnet_sidd_width32_fp16.onnx` | `a9ca266868fad47ce1d19ae2677809e8e69a3c131afbe54ba24c431fe0dc069a` |

## raw-denoise-1

RAW noise reduction (the app's `server/raw_denoise.py`): the RawNIND Bayer denoiser by **Benoit Brummer** ([trougnouf/rawnind_jddc](https://github.com/trougnouf/rawnind_jddc)),
from Brummer and De Vleeschouwer, *Learning Joint Denoising, Demosaicing, and Compression from the Raw Natural Image Noise Dataset* ([arXiv:2501.08924](https://arxiv.org/abs/2501.08924)).
Converted to full-precision ONNX from the author's checkpoint `iter_4350000.pt` (SHA-256 `c1f7de3de24cb12f4803ee65e11cfb467e9a5b80c3cb7126746ef026106c15e0`) by the app's
`scripts/convert_raw_denoise_model.py`; the weights are unchanged. 1 x 4 x 512 x 512 in (red, green, green, blue of the mosaic, 0 at black and 1 at white), 1 x 3 x 1024 x 1024 camera RGB
out, at a brightness of its own. The author offers the weights under GPL-3.0 or CC BY 4.0; they are used and shared here under **CC BY 4.0** (`LICENSE-RawNIND`). The author does not endorse this app.

| File | SHA-256 |
|---|---|
| `raw_denoise_rawnind_bayer.onnx` | `4d1310577ff8b98ca2ca576098a799f5576c0f3a6547184f5e8ede9114270294` |
