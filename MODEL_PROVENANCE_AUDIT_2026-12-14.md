# HyperDrawing Model Provenance & License Audit

- Audit date: 2026-12-14
- Scope: hyper-models manifest v4, the 21 style entries, and the shared YuNet model
- Purpose: record verifiable provenance separately from unresolved weight, dataset, and redistribution questions
- This document is a technical provenance review, not legal advice or a warranty of redistribution rights.

## Executive result

The manifest identifies 21 styles across four model families. The source repository licenses are useful evidence, but they do not automatically prove that every converted ONNX file, checkpoint, embedded text embedding, training image, or mirror copy has the same license.

**Do not treat a family-level source URL as proof that the exact binary in this repository is byte-identical to an upstream artifact or cleared for redistribution.** Keep the current metadata as a declaration pending the file-level checks below; do not upgrade any unresolved entry to "verified".

## Findings by family

### 1. DCT-Net — 7 styles

Styles: `anime`, `3d`, `handdrawn`, `design`, `illustration`, `artstyle`, `sketch`.

Evidence:
- The official [DCT-Net repository](https://github.com/menyifang/DCT-Net) contains an Apache-2.0 LICENSE and documents the release of the named pretrained styles.
- The DCT-Net README says some training examples were collected from the internet and explicitly notes that collected cartoon exemplars could not be provided because of copyright issues.
- The hyper-models README currently says the distributed DCT weights were converted from a public third-party conversion (`ZTMIDGO/Anime`), not downloaded from the official ModelScope distribution.
- The ModelScope DCT model card identifies its model package as Apache License 2.0 and describes training data that includes public datasets and internet-collected portrait images.

Assessment:
- Project/code license: Apache-2.0 is evidenced.
- Official ModelScope package license: Apache License 2.0 is displayed.
- Exact provenance of the ONNX binaries in this repository: **unverified**. The documented conversion source is not the official distribution, and no upstream-to-local SHA-256 mapping is recorded.
- Training-image and style-exemplar rights: **unverified**. The DCT project itself acknowledges copyright limitations around collected exemplars.
- Redistribution status of the exact local converted weights: **needs review**; do not infer it solely from the repository LICENSE.

Required evidence:
1. Identify the exact source checkpoint and revision for each of the seven styles.
2. Record the upstream file URL, revision/commit, source checksum, conversion procedure, and resulting local SHA-256.
3. Confirm that the source checkpoint's license covers redistribution and conversion of weights, not only the source code.
4. Record any dataset/style-image restrictions separately.

### 2. AnimeGANv2 — 3 styles

Styles: `facepaint`, `facepaint_v1`, `celeba`.

Evidence:
- The [bryandlee/animegan2-pytorch repository](https://github.com/bryandlee/animegan2-pytorch) includes an MIT LICENSE.
- Its README documents several pretrained variants, including CelebA-distilled and two face-paint variants.
- The current hyper-models manifest points all three local ONNX files to the repository but does not record the exact upstream checkpoint/variant mapping or upstream file checksums.

Assessment:
- Repository implementation license: MIT is evidenced.
- Exact checkpoint mapping and local ONNX binary identity: **unverified**.
- The MIT license on the implementation repository should not be treated as conclusive proof that every separately trained checkpoint or dataset asset has identical terms.

Required evidence:
1. Map each local file to the exact upstream pretrained variant.
2. Record upstream revision, checkpoint checksum, conversion tool/version, and local ONNX checksum.
3. Confirm the checkpoint-specific license and preserve the required notices.

### 3. Fast Neural Style — 5 styles

Styles: `candy`, `mosaic`, `udnie`, `pointilism`, `rain`.

Evidence:
- The [ONNX Model Zoo README](https://github.com/onnx/models/tree/main/validated/vision/style_transfer/fast_neural_style) declares BSD-3-Clause and identifies [pytorch/examples/fast_neural_style](https://github.com/pytorch/examples/tree/master/fast_neural_style) as the original PyTorch implementation.
- The ONNX README says the models were trained using COCO 2014 training images and refers to the PyTorch example for the style-transfer models.
- The hyper-models README records a conversion and fp16 storage step, but the manifest does not record the exact upstream ONNX/PyTorch artifact revision or source checksum.
- The local files are smaller than the upstream ONNX README's listed model download sizes, so byte identity cannot be assumed.

Assessment:
- ONNX Model Zoo package license: BSD-3-Clause is evidenced.
- Exact local converted binary provenance: **unverified** until source checksums and conversion records are linked.
- Rights for the particular style exemplars and any separately distributed sample images: **not independently verified**. Do not claim that BSD-3-Clause for the repository automatically clears every referenced image.

Required evidence:
1. Record the exact upstream model artifact and revision for each style.
2. Record source checksum, conversion/precision transformation, and local checksum.
3. Keep model-code/model-weight licensing separate from rights in style images and sample assets.

### 4. Generative model family — 6 styles

Styles: `gen_webtoon`, `gen_semireal`, `gen_anime`, `gen_watercolor`, `gen_oil`, `gen_3d`.

The manifest identifies the following components:
- Base style checkpoints: AAM AnyLora AnimeMix, DreamShaper 8, Counterfeit V2.5, and 3D Animation Diffusion.
- LCM-LoRA.
- T2I-Adapter Canny.
- TAESD encoder/decoder.
- Additional shared model components and per-style text embeddings.

Evidence:
- Hugging Face model cards currently display CreativeML OpenRAIL-M for [AAM AnyLora AnimeMix](https://huggingface.co/Lykon/AAM_AnyLora_AnimeMix), [DreamShaper 8](https://huggingface.co/Lykon/dreamshaper-8), and [Counterfeit V2.5](https://huggingface.co/gsdf/Counterfeit-V2.5).
- The 3D mirror card displays CreativeML OpenRAIL-M and identifies a separate original creator/model page. The original creator's exact license and redistribution grant were not independently verified in this audit.
- Existing manifest metadata identifies LCM-LoRA as OpenRAIL++, T2I-Adapter Canny as Apache-2.0, and TAESD as MIT. The TAESD repository LICENSE was checked.
- The hyper-models README records that the generative UNets are merged/converted/quantized and that the adapters, VAE components, and embeddings are packaged together.

Assessment:
- Public model-card license labels are evidence of the stated terms for those model pages, not proof that the exact local merged/quantized ONNX file and every included component has been cleared.
- Exact checkpoint revisions, file hashes, merge recipe, quantization recipe, and per-component license inventory: **incomplete**.
- 3D original-source license and redistribution authority: **unverified**.
- Text embeddings generated from model text encoders should be inventoried with their originating model and transformation metadata; do not assign them a new independent license without evidence.

Required evidence:
1. Pin each source model to an immutable revision and record the exact source file checksums.
2. Maintain a component-level bill of materials for every pack, including base model, LoRA, adapter, VAE, safety component, tokenizer/text encoder, and embeddings.
3. Record merge, conversion, and quantization steps and local artifact checksums.
4. Verify the original 3D model's own license and redistribution permission before representing its mirror's label as sufficient.
5. Include the complete applicable license texts and required notices with redistributed packs.

### 5. Shared YuNet model

The manifest identifies `hd_yunet.onnx` as OpenCV Zoo YuNet with MIT licensing. Keep the upstream model revision and checksum in the same provenance record as the local ONNX checksum; the source URL alone is not a binary identity check.

## Recommended manifest policy

For future metadata revisions, distinguish these fields rather than combining them into a single free-text license string:

- `source_url`: canonical project/model page.
- `source_revision`: immutable tag or commit/revision.
- `source_file`: exact upstream artifact name.
- `source_sha256`: checksum of the upstream artifact.
- `conversion`: conversion, merge, precision, and quantization description.
- `license_id`: SPDX identifier only when the exact artifact's license is verified.
- `license_url`: direct license text or model-card license location.
- `rights_status`: `verified`, `needs_review`, or `unverified`.
- `notes`: separate dataset, style-image, attribution, or redistribution caveats.

Do not mark a weight as `verified` merely because its source-code repository has a permissive LICENSE file.

## Audit limitations

- No model binaries were downloaded or executed as part of this documentation audit.
- No local-vs-upstream binary checksum comparison was performed.
- No legal opinion was obtained.
- Public model-card metadata can change; preserve immutable revisions and license snapshots when completing the audit.
- No build, APK generation, or device test was performed.

## Source references

- DCT-Net: https://github.com/menyifang/DCT-Net
- DCT-Net ModelScope card: https://www.modelscope.cn/models/iic/cv_unet_person-image-cartoon_compound-models/summary
- AnimeGANv2: https://github.com/bryandlee/animegan2-pytorch
- Fast Neural Style ONNX: https://github.com/onnx/models/tree/main/validated/vision/style_transfer/fast_neural_style
- Fast Neural Style PyTorch: https://github.com/pytorch/examples/tree/master/fast_neural_style
- AAM AnyLora AnimeMix: https://huggingface.co/Lykon/AAM_AnyLora_AnimeMix
- DreamShaper 8: https://huggingface.co/Lykon/dreamshaper-8
- Counterfeit V2.5: https://huggingface.co/gsdf/Counterfeit-V2.5
- TAESD: https://github.com/madebyollin/taesd
- OpenCV Zoo YuNet: https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet
