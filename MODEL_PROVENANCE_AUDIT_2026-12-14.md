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
- The GitHub repository metadata for [ZTMIDGO/Anime](https://github.com/ZTMIDGO/Anime) reports no detected license (`license: null`), and its inspected repository tree contains no `LICENSE` file. Its README describes the app as based on DCT-Net but does not itself grant a separate license for the bundled TFLite files.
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

#### DCT-Net file-level mapping (source repository snapshot)

A source-code review of `ZTMIDGO/Anime` confirms the style index mapping:
- `MainFragment.java` maps radio selections to indices 0 through 6 in the order 3D, anime, artstyle, design, handdrawn, illustration, sketch.
- `PathManager.java` maps those indices to asset folders `style/01` through `style/07`.
- `PathManager.getStyleConfig(..., isHeader=false)` loads `model.tflite`; with `isHeader=true`, it loads `model_header.tflite`.
- The source repository snapshot is commit/tree `0c7d0ef690e4831b44e039a27d85727716bba3bf` (2023-11-18).

The following table links the code-confirmed source asset path to the corresponding HyperDrawing manifest entry. GitHub blob IDs are Git object SHA-1 identifiers, **not** SHA-256 file digests. Local SHA-256 values below are copied from manifest v4; local Git blob IDs identify the currently stored objects.

| Source folder / style | Source asset | Source bytes | Source Git blob SHA-1 | Local ONNX file | Local bytes | Local SHA-256 (manifest) | Local Git blob SHA-1 |
|---|---|---:|---|---|---:|---|---|
| 01 / 3d | `model.tflite` | 3,992,632 | `231e61503d7d4846ec5dca3a7facaf7fe3f55b94` | `hd_dct_3d_bg.onnx` | 3,992,777 | `9e87a629635151155ea8a5fa5a4aaca4c41cac225562477f33ef8a9ed24fbfdb` | `ad8844e017cb5d05d41fc1779cc13e377b70e3d4` |
| 01 / 3d | `model_header.tflite` | 3,121,720 | `d7a59644b3cec4d646f472eff001fa9c28b3e144` | `hd_dct_3d_h.onnx` | 3,121,872 | `ea3a43ae2573dad8689a136864f731cecc8e42c763ba5afd1691a069d4fd18f8` | `69ccf87fff4e032a3a7f58213c1f5cc9d5e56c5f` |
| 02 / anime | `model.tflite` | 3,992,632 | `98a4a69f94fef0ca2d607daa87dc773873a8c59a` | `hd_dct_anime_bg.onnx` | 3,992,777 | `45b160cf181f7387a74be0a76db2260de34e4b80e3b449a7e1776571e219edc4` | `297553ca864fffa249eb3b5580dbbb0be7a3e77c` |
| 02 / anime | `model_header.tflite` | 3,121,720 | `65fcbadd00cbd85a7fa4c8b1d1caf84f3ef57634` | `hd_dct_anime_h.onnx` | 3,121,872 | `d86f85ddc95cc296161eb6cc36421a4b21d97ba57ff3461c86e29864a4bcf8a7` | `179bc8e431b423f649f5ec78b03d371136e433ee` |
| 03 / artstyle | `model.tflite` | 3,992,632 | `e06153f8940ea08620fa1e49a9e1db08031592ec` | `hd_dct_artstyle_bg.onnx` | 3,992,777 | `3a7381dec91c4c16d8805c35f2a510354571dcbb7d6a120c4ccac011ae5f9892` | `7f41e82178ea0b789f17a19d141a5700326d85ca` |
| 03 / artstyle | `model_header.tflite` | 3,121,720 | `8f59494bb0f207e4f4289a45fa658d6df3e52db7` | `hd_dct_artstyle_h.onnx` | 3,121,872 | `4cf7815ce676e454f149cb5342507d1c41ca12cd3353debdbd910da69fe5de0c` | `a7a8f1720e01a781e90ae6bc90ee4624adf8e824` |
| 04 / design | `model.tflite` | 3,992,632 | `c58a65787ebc2ca7e104592122bbb309f2dd9d32` | `hd_dct_design_bg.onnx` | 3,992,777 | `c55b3f18690aa7e0f62100ce5c360be7dda4cb5ad5220b3635fc8135bb431904` | `ca6a0489349ccc0bd0d197fac5141717778dfb5f` |
| 04 / design | `model_header.tflite` | 3,121,720 | `a87ab97bf7efae1dfe160588c31448a7d2751627` | `hd_dct_design_h.onnx` | 3,121,872 | `f8c599d871703adf9b84b12e5cc4e7bc6431a19add5fecb8382e335e979cb7d9` | `ee3bae147f8c2d0e89b32ea02d919dff35a9acfd` |
| 05 / handdrawn | `model.tflite` | 3,992,632 | `4847e7e4e6ba43f19ca96d39f8c6093c69f05af6` | `hd_dct_handdrawn_bg.onnx` | 3,992,777 | `ed7e0000eb186d8f4c0a876fe04c71a1ee160826cc527b977a0c8272ffa22e19` | `f0713b13f1bc501ccbedfb0059677c9fdea4fd98` |
| 05 / handdrawn | `model_header.tflite` | 3,121,720 | `44161b2079fe30691fb4eada828f5ce85fb7d08a` | `hd_dct_handdrawn_h.onnx` | 3,121,872 | `678f5a0f64daa6e8e8a625ade31da84a97dc7c744e649f900d6d57b3bcc01d76` | `6b8133bea03ca8973fb45c83476e652241fe094b` |
| 06 / illustration | `model.tflite` | 3,992,632 | `542b9683f990721ace1b46201ca8aaf38413f073` | `hd_dct_illustration_bg.onnx` | 3,992,777 | `a10865dff929bbd24e091a8fe8d502326546a7af0c6037c709c86ad984f714e4` | `eae40b641b255b379205284f011c4d8a89a097b9` |
| 06 / illustration | `model_header.tflite` | 3,121,720 | `a867e94f43d87b5ecf8cdeea126792bc938ab604` | `hd_dct_illustration_h.onnx` | 3,121,872 | `b4c4f279675b73595f14bf33e37a22530e0f6389d6205ef09e5c923eb8103049` | `96773638f3697408e42290a164a3a1a95a474c24` |
| 07 / sketch | `model.tflite` | 3,992,632 | `b3842f55be9b0814874b564635dbaac7e620d958` | `hd_dct_sketch_bg.onnx` | 3,992,777 | `30af9ad4e1d10f90c94578093a765d3b8d6726e4955eaf6da5231aaa166a387e` | `995558b2e2145fd2e6193ee38312f1a1b1f9fa11` |
| 07 / sketch | `model_header.tflite` | 3,121,720 | `313f57ff209e83e5614932b10106866524d40d93` | `hd_dct_sketch_h.onnx` | 3,121,872 | `48c156d08adaddb8dea0654083dfa7f42828ac0393256ec63eff090fc3674797` | `d4a30527a00168e1da9b76077aaf3150684ca455` |

Size comparison:
- All seven source `model.tflite` files are 3,992,632 bytes; each corresponding local `*_bg.onnx` is 3,992,777 bytes (**+145 bytes**).
- All seven source `model_header.tflite` files are 3,121,720 bytes; each corresponding local `*_h.onnx` is 3,121,872 bytes (**+152 bytes**).
- This repeated size relationship plus the exact style-index mapping is strong corroboration of the documented conversion lineage, but **size equality is not content identity**.
- GitHub's repository connector exposed source binary Git blob IDs and sizes, but not binary bytes suitable for a SHA-256 comparison in this audit. Therefore, source-file SHA-256 values and direct tensor/weight equivalence remain **unverified**.
- Do not relabel the local ONNX weights as byte-identical to the TFLite source. The ONNX files are transformed artifacts, and their conversion script/tool version is not yet tied to an immutable source revision in this record.

Source code references:
- [ZTMIDGO/Anime MainFragment.java](https://github.com/ZTMIDGO/Anime/blob/0c7d0ef690e4831b44e039a27d85727716bba3bf/app/src/main/java/com/demo/amime/ui/MainFragment.java)
- [ZTMIDGO/Anime PathManager.java](https://github.com/ZTMIDGO/Anime/blob/0c7d0ef690e4831b44e039a27d85727716bba3bf/app/src/main/java/com/demo/amime/manager/PathManager.java)
- [ZTMIDGO/Anime source tree](https://github.com/ZTMIDGO/Anime/tree/0c7d0ef690e4831b44e039a27d85727716bba3bf/app/src/main/assets/style)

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


#### AnimeGANv2 file-level checkpoint inventory (upstream snapshot)

The upstream repository was pinned to commit `25d7b017267208dfaf34026aa3425e518372aa2f` (tree `b7eaaf836086243b220c17ae5cd9ed29063fe4e1`). At that snapshot, `hubconf.py` maps the public pretrained names to these checkpoint paths. The upstream Git blob IDs below are Git object SHA-1 identifiers, not SHA-256 file digests.

| HyperDrawing style / local ONNX | Local bytes | Local SHA-256 (manifest v4) | Local Git blob SHA-1 | Candidate upstream checkpoint | Upstream bytes | Upstream Git blob SHA-1 | Mapping status |
|---|---:|---|---|---|---:|---|---|
| `facepaint` / `hd_facepaint.onnx` | 4,329,476 | `df2098905538dd449f96a648ad3023a4893c5efe02b0a62112330cc950c2fde6` | `5984ca05cb932f9e68829e182716ae786d487620` | `weights/face_paint_512_v2.pt` | 8,601,086 | `d75102f8f201ddaf8dbe6b913b1a97585b55f838` | **Probable only**; inferred from the unversioned style name and the repository's v2/default convention |
| `facepaint_v1` / `hd_facepaint_v1.onnx` | 4,329,476 | `c961039c0fee20cb7413f50fbcf2822fb6fb192875958f2820ed7a0d1c6d0685` | `43a1160f471689a1550bcc6c72074a704019a304` | `weights/face_paint_512_v1.pt` | 8,603,556 | `19c1a1da4d9580186109a2b055d91044e5127de6` | **Probable only**; filename suffix aligns, but no export log ties it to this checkpoint |
| `celeba` / `hd_celeba.onnx` | 4,329,476 | `e82a3d9b971e5b796756ec1c5a4bc51bfcfd2c5edcbdb71b25f2c40ce038dce3` | `717823eeaeadec0178ae600eff97c6427833123f` | `weights/celeba_distill.pt` | 8,603,556 | `3b7ea61b02254980831cc3bc77af30666dbc999c` | **Probable only**; name aligns with the documented CelebA-distilled model, but no export log ties it to this checkpoint |

The source README documents the pretrained identifiers `celeba_distill`, `face_paint_512_v1`, and `face_paint_512_v2`. Its `hubconf.py` maps those identifiers to `weights/<identifier>.pt`. The same README describes the Webtoon Face checkpoint as distilled from a webtoon-face model using CelebA-HQ images, and describes Face Portrait v1/v2 as trained on 512×512 face images. These descriptions support candidate identification, not proof of the local conversion input.

Size comparison:
- Each local ONNX file is 4,329,476 bytes.
- The v1 and CelebA source checkpoints are 8,603,556 bytes; the v2 checkpoint is 8,601,086 bytes.
- The local size is approximately half the checkpoint size, consistent with the hyper-models README's stated fp16 storage, but size alone does not prove which checkpoint was converted or that the model tensors are equivalent.
- The upstream checkpoint Git blob IDs and local ONNX Git blob IDs are recorded above. They are not directly comparable content hashes because they identify different formats and transformations.
- No upstream checkpoint SHA-256, local conversion log, exporter script/version, ONNX graph inspection, or tensor-level comparison was obtained in this audit. Exact checkpoint-to-ONNX lineage therefore remains **unverified**.

License and training-data caveats:
- The pinned upstream repository contains an MIT LICENSE. This establishes the repository's stated software license, but this audit does not treat that alone as a definitive checkpoint-specific redistribution grant.
- The upstream README says the Webtoon Face checkpoint was distilled from a webtoon-face model and used CelebA-HQ images. The face-portrait checkpoints are described as trained on face images. Dataset and image rights are not independently established here.
- Keep the manifest's current MIT label as repository-level metadata pending checkpoint-specific confirmation; do not upgrade the local weight redistribution status to verified.

Required follow-up:
1. Locate the original export command or reproducible conversion script and identify the exact checkpoint path for each ONNX file.
2. Record the upstream checkpoint SHA-256, immutable source commit, PyTorch/ONNX exporter versions, opset, and conversion options.
3. Recompute local ONNX SHA-256 from the actual checked-out files and compare it with manifest v4.
4. Review checkpoint-specific redistribution terms and the provenance/rights of training datasets and any embedded samples.


#### Fast Neural Style file-level model inventory

The ONNX Model Zoo source was pinned to commit `c5cae0f1942c8d7727372c7b1f6b485aa39e4421` (tree `51235c13869283cc6fdd6e28647c42ce67a5e6ae`). The source ONNX files are Git LFS pointers in that tree. The pointer records provide the upstream content SHA-256 and exact byte size; Git blob IDs identify the small pointer files, not the ONNX binaries themselves.

| HyperDrawing style / local ONNX | Local bytes | Local SHA-256 (manifest v4) | Local Git blob SHA-1 | Candidate upstream ONNX file | Upstream bytes | Upstream LFS SHA-256 | Upstream pointer Git blob SHA-1 | Mapping status |
|---|---:|---|---|---|---:|---|---|---|
| `candy` / `hd_fns_candy.onnx` | 3,378,552 | `390ac38a19e9b843fe0e87664efb60f141fb331e9d47d3b6c34cee4d31c3e7ba` | `b73067b8dbcc085b2c90651b927dedc89c00f2b7` | `candy-9.onnx` | 6,728,029 | `9d11a3529d1e547da6ae07201d93484dbab2ec0a3614535752c8f40f0fe2968a` | `af80f462a4c5cfb6aabc6bc63121445be6102c0b` | **Probable**; style name matches, but opset-9 selection and conversion input are not logged |
| `mosaic` / `hd_fns_mosaic.onnx` | 3,378,552 | `c4015182db9703ceac67d60461f490ee5a0db23532bbc7a868ca5d7e2e0f94b5` | `9d62f2dc2ac21d0764e9b3cfdbe9e86ac3ad0857` | `mosaic-9.onnx` | 6,728,029 | `fa646dedade881243f8d5a2ceb7de2b93675b21fc24f7482894ac4851a9a0a47` | `63dd19601e1c98634af63fea129bda4240fd055a` | **Probable**; style name matches, but opset-9 selection and conversion input are not logged |
| `udnie` / `hd_fns_udnie.onnx` | 3,378,552 | `a223983627d60dcaa2dbd05665319a8a2bfae7faa380b3c1e327d8f36a0c93ae` | `340419d8fc3b9627792c7647efd3664de85058a4` | `udnie-9.onnx` | 6,728,029 | `8656b6ce7dec8f22ee13c2d557d6b67bd6f550dde88d0f2e7c9972aeb765cc0d` | `fef28fd7c60ddcc5969363d3bdd26eacc9811932` | **Probable**; style name matches, but opset-9 selection and conversion input are not logged |
| `pointilism` / `hd_fns_pointilism.onnx` | 3,378,552 | `df6772d5353c97024f6c7aed33feb0dfddcd3c68843770d26061da3ec0bbedb0` | `445b8d2f9fb25de11987d38cdabfadac415d4686` | `pointilism-9.onnx` | 6,728,029 | `5ee2b8d4d6bc60a777f54e0fe96a1b717360a004b79d56c67390d4a975b14d98` | `ce35a4f41ce6e98da80240ae605146b93574113b` | **Probable**; style name matches, but opset-9 selection and conversion input are not logged |
| `rain` / `hd_fns_rain.onnx` | 3,378,552 | `aaf585fd2e8a0b8101cf6befa0ba7dde3ae5eaa371798dfcaeab62a78980acb6` | `e7374237f38729dfb681898772048e6e4f7c044e` | `rain-princess-9.onnx` | 6,728,029 | `4162912e6f75fedef6f810ae989b9e10d3d5d43308dab34b027c850cf255e152` | `e5ef63fb7919b1db0b55baf848c73369459bcf85` | **Probable**; style name matches, but opset-9 selection and conversion input are not logged |

Evidence and limitations:
- The pinned ONNX Model Zoo README lists the five matching style names in both opset 8 and opset 9 variants. Its current table links to the opset-9 files first, but the local manifest does not record an opset or exact source URL. Therefore the `*-9.onnx` rows above are candidates, not proven exact inputs.
- Each upstream LFS pointer records a 6,728,029-byte ONNX binary and the source SHA-256 shown above. Each local ONNX file is 3,378,552 bytes (roughly half the source size), consistent with the hyper-models README's statement that weights are stored in fp16. This size relationship does not prove that a specific source binary was converted.
- The ONNX Model Zoo `dependencies/conversion.ipynb` documents exporting PyTorch checkpoints to ONNX, but does not document the subsequent local fp16 transformation used for these HyperDrawing files. No local conversion script, exact source-opset record, exporter/tool version, or tensor-level comparison was obtained.
- Source-to-local byte identity is not expected after fp16 conversion. Exact graph/weight equivalence and the precise ONNX source variant remain **unverified**.

License and data-rights caveat:
- The pinned model README contains SPDX `BSD-3-Clause` and ends with a BSD-3-Clause license declaration. However, the ONNX repository root `LICENSE` at the same revision is Apache-2.0, and the Hugging Face model-card metadata for the corresponding model pages has also shown Apache-2.0. This is a license-metadata discrepancy. Do not silently resolve it by assuming the root license or the model-card metadata overrides the model-directory SPDX declaration; obtain a maintainer clarification or an artifact-specific license statement before making a definitive redistribution claim.
- The model README says the original fast-neural-style models were trained using COCO 2014 training images and points to `pytorch/examples/fast_neural_style` as the original implementation. The PyTorch example README documents the style images and downloadable saved models. Rights in the individual style exemplars and training data have not been independently cleared by this audit.
- Keep the manifest's BSD-3-Clause declaration marked as **needs license-scope confirmation** until the conflicting declarations are reconciled. Do not describe redistribution rights for the five local ONNX files as fully verified.

Required follow-up:
1. Record the exact source ONNX opset (8 or 9) and the source LFS SHA-256 selected for each style.
2. Preserve the actual fp16 conversion script, ONNX Runtime/ONNX tool versions, conversion flags, and a reproducible output hash.
3. Resolve the BSD-3-Clause versus Apache-2.0 declaration conflict for the model artifacts in writing.
4. Review the style exemplar and training dataset rights separately from the implementation/model repository license.


## Generative model pack audit (all six styles and shared components)

Audit scope: all six `family=gen` entries in manifest v4, their common ONNX components, derived text-embedding binaries, and the current exporter sources in `RichJaeHo/hyper-app`. This section records what the checked-in source actually proves and separates it from mutable upstream references and unverified conversion lineage.

### Six style-to-base-model assignments

| Style ID | Manifest base model reference | Model-card license metadata | Local merged/quantized UNet |
|---|---|---|---|
| `gen_webtoon` (웹툰) | `Lykon/AAM_AnyLora_AnimeMix` | CreativeML OpenRAIL-M | `hd_gen_unet_aam.onnx` |
| `gen_semireal` (반실사 화보) | `Lykon/dreamshaper-8` | CreativeML OpenRAIL-M | `hd_gen_unet_a.onnx` |
| `gen_anime` (애니) | `gsdf/Counterfeit-V2.5` | CreativeML OpenRAIL-M | `hd_gen_unet_cf.onnx` |
| `gen_watercolor` (수채화) | `Lykon/dreamshaper-8` | CreativeML OpenRAIL-M | `hd_gen_unet_a.onnx` |
| `gen_oil` (유화) | `Lykon/dreamshaper-8` | CreativeML OpenRAIL-M | `hd_gen_unet_a.onnx` |
| `gen_3d` (3D 캐릭터) | `Yntec/3Danimation (manifest mirror; README also links CivitAI 118086)` | CreativeML OpenRAIL-M on mirror; original lineage/terms unresolved | `hd_gen_unet_3da.onnx` |

The Hugging Face model cards currently show CreativeML OpenRAIL-M for DreamShaper 8, AAM AnyLora AnimeMix, Counterfeit V2.5, and the Yntec 3Danimation mirror. AAM's card identifies it as fine-tuned from Stable Diffusion v1.5. These model-card labels are evidence of the displayed terms, not proof that every source component, training image, mirror, or converted local artifact has cleared redistribution rights.

### Reproducible transformation facts from checked-in exporter code

Exporter source files and their Git blob IDs:

| Source file | Git blob SHA-1 |
|---|---|
| `tools/imggen/gen_pack.py` | `677cf8386acc0ce03dcd6afb1393359c4fccffbe` |
| `tools/imggen/gen_adapter.py` | `f460a00e70553527757b8a5595b0df8347f9dd5c` |
| `tools/imggen/gen_embed.py` | `0a81cbdfd457d8b1482c489d7d6b6d0da92ca78a` |
| `tools/imggen/gen_export.py` | `ab402c792a487e56e5405c3958a04a06cb69bb62` |
| `.github/workflows/gen-export.yml` | `b81c29885fbfda89d6ceba0a1be48a48a2aeaecd` |

1. **Base UNet and text encoder:** `gen_pack.py` reads `CFG["repo"]`, loads that repository with `StableDiffusionPipeline.from_pretrained(REPO, torch_dtype=torch.float32)`, and does not pass an immutable `revision`. It loads `latent-consistency/lcm-lora-sdv1-5`, fuses the LoRA into the UNet, then exports the UNet wrapper with ONNX opset 17 and dynamic spatial axes. The ONNX is dynamically quantized to QUInt8 for Conv/MatMul/Gemm. Thus the local engine is a derivative of the selected base model plus LCM-LoRA, not a standalone base checkpoint.
2. **LCM-LoRA source:** Hugging Face API snapshot reports repository revision `cf2fced511dbe7e26c8d1d397e728fbab875db4b`, license metadata `openrail++`, and base model `runwayml/stable-diffusion-v1-5`. The exporter does not pin that revision, so the recorded SHA is a current inspected snapshot, not proof that this exact revision was used for the local exports.
3. **T2I-Adapter:** `gen_adapter.py` loads `TencentARC/t2iadapter_canny_sd15v2` by mutable repo ID, exports ONNX opset 17, then dynamically quantizes weights to QUInt8. The model card displays Apache-2.0. The local manifest names the shared file `hd_gen_adapter.onnx` (77,104,016 bytes), but the current script emits `hd_gen_adapter_canny.onnx` and `hd_gen_adapter_canny_int8.onnx`. This filename/output mismatch means the current checked-in script alone does **not** prove that the manifest artifact was produced by that exact run or that exact output.
4. **TAESD:** `gen_export.py` loads `madebyollin/taesd`, exports encoder and decoder ONNX files with opset 17. The model card displays MIT. No immutable revision is passed to `from_pretrained`.
5. **Text embeddings:** `gen_pack.py` computes each style embedding from the selected model's own tokenizer and text encoder and serializes float32 `[1,77,768]` arrays. It also creates a negative-prompt embedding per model pack. The style prompt strings are supplied through runtime `CFG`; the repository contains defaults in `gen_embed.py`, but there is no committed run configuration proving the exact strings used for every published embedding.
6. **NSFW classifier:** README identifies `opennsfw2` (MIT implementation) and Yahoo Open-NSFW weights (BSD-2). The current checked-in exporter scripts do not contain the ONNX conversion path for `hd_nsfw.onnx`; no exact upstream checkpoint revision, export script, preprocessing graph, or conversion record is available in this repository snapshot. Therefore the implementation license cannot be treated as proof of the ONNX weight artifact's full provenance.

### Local generated artifact inventory

The following assembled UNet digests and sizes are read from manifest v4. The repository stores each assembled ONNX as ten Git-tracked parts; part SHA-1 values below are Git blob identifiers (not SHA-256 of the assembled model).

| Assembled ONNX | Bytes | Manifest SHA-256 | Style |
|---|---:|---|---|
| `hd_gen_unet_a.onnx` | 863,463,718 | `ea8769b3379d090a69d6e17cd00c1ba9c3ea1f792567fad1a3fdde6b2ca9efe0` | gen_semireal |
| `hd_gen_unet_aam.onnx` | 863,463,717 | `ad1a136604d7fda5b097b73966d69fa526946c7eddcf372d217dcd96aa26a1e0` | gen_webtoon |
| `hd_gen_unet_cf.onnx` | 863,463,716 | `918d85249be43b5a1a379ce47211c19beb1849014de64a3e7b57057c586e850d` | gen_anime |
| `hd_gen_unet_3da.onnx` | 863,463,715 | `bde1a0cc2e08621f15f42f9911b4b4c7eb6a69b6f6ab4254ae26ed4762709dc8` | gen_3d |

#### All tracked UNet part blobs

| Git path | Bytes | Git blob SHA-1 |
|---|---:|---|
| `models/hd_gen_unet_a.onnx.part00` | 95,000,000 | `9566f103695fdc8e7858319eca8d73da7b98f95c` |
| `models/hd_gen_unet_a.onnx.part01` | 95,000,000 | `dc6b3a5ead1deaf97fae3f47d4b7d23fa5648115` |
| `models/hd_gen_unet_a.onnx.part02` | 95,000,000 | `d84eb4d66718d6dbed93374c9e7898cee001aa4a` |
| `models/hd_gen_unet_a.onnx.part03` | 95,000,000 | `704c728ecb57412539815138344bc0d0e77ef7f0` |
| `models/hd_gen_unet_a.onnx.part04` | 95,000,000 | `bdb2f16640d18177ec961f6ef25fda2a881271bb` |
| `models/hd_gen_unet_a.onnx.part05` | 95,000,000 | `750d1f42ccb62b1966030194aa5314c6b0e852c4` |
| `models/hd_gen_unet_a.onnx.part06` | 95,000,000 | `ccbe0d4bb457d8dedf9ae720c0546d28c4d76e9c` |
| `models/hd_gen_unet_a.onnx.part07` | 95,000,000 | `4a5af73dff6c3ccd1c7f8eaf4d35f5cc32046525` |
| `models/hd_gen_unet_a.onnx.part08` | 95,000,000 | `62916cc870f162ec575f8c27284130a16ba0acff` |
| `models/hd_gen_unet_a.onnx.part09` | 8,463,718 | `1f96584937f61ce4b2683243c5e4f8f8623677e6` |
| `models/hd_gen_unet_aam.onnx.part00` | 95,000,000 | `b3457c4423808e96f789164f76069adc901491ca` |
| `models/hd_gen_unet_aam.onnx.part01` | 95,000,000 | `51f7e05f238bd683345d712eee76c61b2485509e` |
| `models/hd_gen_unet_aam.onnx.part02` | 95,000,000 | `27ebdd038126ba26a97c229608fb9723fb49005c` |
| `models/hd_gen_unet_aam.onnx.part03` | 95,000,000 | `fd7e7e50834c806e5860c1818a1fa704591d1a55` |
| `models/hd_gen_unet_aam.onnx.part04` | 95,000,000 | `35fdb2baeecd72e15cc23456160ec8d16e79c495` |
| `models/hd_gen_unet_aam.onnx.part05` | 95,000,000 | `a0a854e153fcf1392baaaf3c36ac2a8882d8ea6a` |
| `models/hd_gen_unet_aam.onnx.part06` | 95,000,000 | `8108d0a58b8dd9b9977e19f10644d6bba5bdcd47` |
| `models/hd_gen_unet_aam.onnx.part07` | 95,000,000 | `ab80eb3f4f476da7859e115fc3bcf803e8b55609` |
| `models/hd_gen_unet_aam.onnx.part08` | 95,000,000 | `32da5551ed92dba0d0369f721a4d5745330fd912` |
| `models/hd_gen_unet_aam.onnx.part09` | 8,463,717 | `e27b41e4b60d2e37f892d365e957fa4fa88a12e7` |
| `models/hd_gen_unet_cf.onnx.part00` | 95,000,000 | `95e795cea9045969b78236e6e739bfd4a9c9e295` |
| `models/hd_gen_unet_cf.onnx.part01` | 95,000,000 | `b44a9eecb92bb0952cea4da615984b7dc7ecf8cb` |
| `models/hd_gen_unet_cf.onnx.part02` | 95,000,000 | `7c04dfdf057590ca5621c45e2bb612ecbc3dad46` |
| `models/hd_gen_unet_cf.onnx.part03` | 95,000,000 | `1cd41e0fb8fe0780b624231d9d6106bf389c0004` |
| `models/hd_gen_unet_cf.onnx.part04` | 95,000,000 | `e07812783a19385dec9492c4ab6a142afc0a3ec2` |
| `models/hd_gen_unet_cf.onnx.part05` | 95,000,000 | `281af969994a4623244871af2ded44878d7f3c96` |
| `models/hd_gen_unet_cf.onnx.part06` | 95,000,000 | `33255a9fef8c3db51afa1a16c1b6911fd619c9cd` |
| `models/hd_gen_unet_cf.onnx.part07` | 95,000,000 | `5877b053e9ad929bdd47b5f0978e985c73153f51` |
| `models/hd_gen_unet_cf.onnx.part08` | 95,000,000 | `bf08f93285ce234b67316b4d6354b7ed5db70653` |
| `models/hd_gen_unet_cf.onnx.part09` | 8,463,716 | `a372a7c6543d82c19cd85c8036b6cbfa9559b6a1` |
| `models/hd_gen_unet_3da.onnx.part00` | 95,000,000 | `6b36363416bfdd8d5bd4ca6e978a5c59cf804361` |
| `models/hd_gen_unet_3da.onnx.part01` | 95,000,000 | `4cb3766d3c24666d5be1f4e3f06a91582bd9fefc` |
| `models/hd_gen_unet_3da.onnx.part02` | 95,000,000 | `0ddac5b96538ba6f6762b227329b2841c810c4d7` |
| `models/hd_gen_unet_3da.onnx.part03` | 95,000,000 | `391fff6442bf982afe2efb32751b12283b84de7c` |
| `models/hd_gen_unet_3da.onnx.part04` | 95,000,000 | `5c0cedfc73de49cbfe23a774d0dd3899b9bd0333` |
| `models/hd_gen_unet_3da.onnx.part05` | 95,000,000 | `c38f59be3630c059dc66be0891878ef8368f52c1` |
| `models/hd_gen_unet_3da.onnx.part06` | 95,000,000 | `0d134f8778da245ec379fa0be4569da3b7329e80` |
| `models/hd_gen_unet_3da.onnx.part07` | 95,000,000 | `89a4cab518e1a857a2c56162f5cb4d6996e3655c` |
| `models/hd_gen_unet_3da.onnx.part08` | 95,000,000 | `be1a205e71482a7df0dc403bdb4f04028d0065a3` |
| `models/hd_gen_unet_3da.onnx.part09` | 8,463,715 | `ba88eef2095efc7a6e74775e860232eef011a209` |

#### Shared and per-style generated files

| File | Bytes | Manifest SHA-256 | Git blob SHA-1 |
|---|---:|---|---|
| `hd_gen_adapter.onnx` | 77,104,016 | `2c3bace514cf1e883a72b84c88ce7287f8c994223cd9edc284effd032b7c5635` | `b05064e7b38b0ef79a9d5bfbfb68e7dade18df39` |
| `hd_gen_taesd_enc.onnx` | 4,910,603 | `19110d93d77b6e5fa5a57cac6d35e468765254e77fe02d6065b19ed0e5494d56` | `19768d4f5f4da4330ffa1ed32d2c663b378ef29b` |
| `hd_gen_taesd_dec.onnx` | 4,912,510 | `a63b4d2dd146254f9cddb2744f5d8487f8f36f9cf285078df6d2149449f1fc66` | `8395778c149753e61d923a35cb8dff428cbf51ab` |
| `hd_nsfw.onnx` | 12,000,399 | `efb30dc80682b0933f3e903b2c3f598f05a2792694560556cd907ca9b67d79fa` | `34a94448d0bd665de5db0b6e015976aa95803a7e` |
| `hd_gen_neg_aam.bin` | 236,544 | `c1ce913faa157d76eccdb9682c43c481f733762b947332b339626bc1c07d6b60` | `87ad29cd6163a47723914289a98e3b19081245a1` |
| `hd_gen_neg.bin` | 236,544 | `20d0a4eb9417e22e8c4c1db39517a7a460c82a2877a1385819e7486528568eaa` | `735f82f070e1f058ec127526e62052af95c8cecd` |
| `hd_gen_neg_cf.bin` | 236,544 | `9792916a42fb1f943beb2e30c72cc8cb9f40daaf91d984b01171dda12a026af4` | `eef518b48a889fcfe9a294e3e724f90ede65ab0c` |
| `hd_gen_neg_3da.bin` | 236,544 | `febde5ac79e96cbc3ea8e992082b29afb4341c1b3de00a04826db10a7e8c1b88` | `33b3fbdb87d759a4731d271f8310c739df906a4c` |
| `hd_gen_webtoon.bin` | 236,544 | `39ed2bbfc61b878a1215f4a38d230381b386d1e57bef18298f1fc0d504e9fc22` | `48efc885e9e0c3378236054055a5c608b4a8fb23` |
| `hd_gen_semireal.bin` | 236,544 | `5700ed170bdd1521d975c3724dfa7a4bda5f6c349cd7ca47f9b83f7ceae97048` | `0e37e23aeb59524198098fc8838375c9898ea07c` |
| `hd_gen_anime.bin` | 236,544 | `52564490393de941cb8c3455a091ae252968fee6750e0d2ed4405b77659d9493` | `09ab669d17e2ef0b59a37b0420656d10265785dc` |
| `hd_gen_watercolor.bin` | 236,544 | `873ee87bccb4f0197e1c76dfee5650beca5459d9d0d5acec81b4c4840fa38cda` | `3e0b60ae4c6150d3520aee07f5abd83684bc9719` |
| `hd_gen_oil.bin` | 236,544 | `504a0a5f637834db3321b2883331bf101adc2e86164941693164849f63355985` | `b274e5664f1f825bfd54bf8939d79d608d3debfa` |
| `hd_gen_3d.bin` | 236,544 | `f4ad7c6aa1c3cb61c162d587a8edb971b0382452da172085d3610dc82277563e` | `2afc8882c7a56ab08a430814c43d0d4e015cf2cd` |

Manifest values above were read from the checked-in manifest and Git tree. The audit did not download/reassemble the model parts or recompute SHA-256 from the actual binary bytes; these are recorded manifest claims, not independent binary verification.

### License and lineage assessment

- **Base checkpoints:** The four model cards above currently display CreativeML OpenRAIL-M. That license family contains use restrictions and redistribution conditions; preserve the exact license text and model-card attribution with each redistributed derivative. A short metadata label is not a substitute for checking the full license version and its attachment to each checkpoint.
- **LCM-LoRA:** Model card metadata displays OpenRAIL++; the upstream inspected immutable snapshot is `cf2fced511dbe7e26c8d1d397e728fbab875db4b`. Because the exporter does not pin a revision, the local fused UNets are not tied to that exact snapshot.
- **T2I-Adapter:** Model card displays Apache-2.0. However, the checked-in script's output names do not match the manifest artifact name; retain the manifest artifact as provenance-incomplete until the actual export/rename record is found.
- **TAESD:** Model card displays MIT. Local ONNX export script is present, but the source revision and package versions are not pinned.
- **3D animation model:** The manifest points to `Yntec/3Danimation` and CivitAI model ID 118086. The Hugging Face mirror displays OpenRAIL-M, but this audit has not established whether the mirror is the original creator's canonical release, whether its terms cover the original model artifact, or whether all underlying assets have the same grant. Treat creator/source lineage and redistribution rights as **unresolved**.
- **NSFW classifier:** README attributes implementation and weights to different origins (opennsfw2 MIT / Yahoo Open-NSFW BSD-2). The local ONNX conversion provenance is missing, so preserve both notices and do not infer the ONNX artifact is fully cleared from the wrapper package license alone.
- **Base model and derived artifacts:** The local UNet files fuse LCM-LoRA into the base UNet and apply dynamic int8 quantization; the style embedding files are generated from the selected model's text encoder. These are derivative artifacts. Their redistribution analysis must include both the base checkpoint and LCM-LoRA terms, plus applicable model-card restrictions. The style embeddings do not have independent upstream model IDs or licenses.

### Status by component

| Component | Source identification | Local file linkage | License metadata | Overall status |
|---|---|---|---|---|
| 6 style IDs | Manifest identifies 4 base model repositories | Exact local manifest file names, sizes, SHA-256 values recorded | OpenRAIL-M on model cards | Source family identified; exact upstream revisions not pinned |
| 4 fused/quantized UNets | Base repo + LCM-LoRA transformation code | Manifest SHA-256 + 40 part Git blob IDs recorded | Combined base OpenRAIL-M + LCM-LoRA OpenRAIL++ | **Lineage probable; exact input revisions and binary recomputation unverified** |
| LCM-LoRA | `latent-consistency/lcm-lora-sdv1-5` | Fused into each UNet; no standalone local LoRA file | OpenRAIL++ | Upstream revision inspected; exporter does not pin it |
| T2I Canny adapter | `TencentARC/t2iadapter_canny_sd15v2` | Shared local ONNX hash recorded | Apache-2.0 | **Output filename mismatch; exact artifact lineage unverified** |
| TAESD encoder/decoder | `madebyollin/taesd` | Both local ONNX hashes recorded | MIT | Export code exists; upstream revision unpinned |
| Style/negative embeddings | Selected model text encoder + runtime prompt | Local hashes recorded | Inherit source model/encoder terms | Prompt config and exact source revisions unpinned |
| NSFW ONNX | README says opennsfw2 + Yahoo Open-NSFW | Local hash recorded | MIT code / BSD-2 weights per README | **ONNX exporter and exact checkpoint linkage missing** |
| 3D model | Yntec mirror + CivitAI ID reference | Local 3D engine and embedding hashes recorded | Mirror displays OpenRAIL-M | **Canonical creator and source artifact rights unresolved** |

### Required release-gate remediation

1. Commit a lockfile for each base model, LCM-LoRA, T2I-Adapter, and TAESD: immutable repository revision, exact files, upstream SHA-256, license URL/text, and download date.
2. Preserve the runtime `CFG` JSON and full exporter report for each of the four UNet packs, including selected repository ID, exact revision, prompt strings, Python/PyTorch/Diffusers/Transformers/PEFT/ONNX/ONNX Runtime versions, quantization settings, and resulting SHA-256.
3. Reconcile `hd_gen_adapter.onnx` with the current exporter output names; either record the actual rename/producer or regenerate it from a pinned source and update manifest in a separate reviewed change.
4. Add the missing NSFW ONNX conversion script and source checkpoint hash; document Yahoo Open-NSFW BSD-2 notice separately from opennsfw2 MIT code.
5. Obtain canonical creator/rights evidence for the 3D animation model; a mirror's model-card license tag alone is insufficient.
6. Reassemble each ten-part UNet in a controlled verification job and recompute SHA-256 against manifest v4. This audit did not execute builds or model inference.
7. Do not label the full generative pack "license verified" until the above evidence is attached.



## 8. 재귀 전체 저장소·실행자산 분류 (2026-12-14)

### 범위와 확인 방법

Git tree의 `main` 스냅샷을 재귀 조회하고, HyperDrawing 관련 파일·모델 manifest·모델 생성 스크립트·앱 프로젝트 패키지·프로젝트 설계 문서를 교차 확인했다.

- `hyper-models`: 79개 파일, 모델 바이너리와 manifest/README 전수 확인.
- `hyper-app`: 424개 파일, HyperDrawing 코드·모델 manifest·포함 모델·타일 이미지·모델 생성 도구·프로젝트 패키지 확인.
- `hyper-container`: 138개 파일, HyperDrawing 설계/상태 문서의 모델·이미지·라이선스 언급 확인.
- 앱 내 `Resources/Raw/hd/models.json`과 `hyper-models/manifest.json`은 동일 Git blob SHA `af02e8fcdd647a9098b794ea1ded1fa313964b64`로 일치한다.
- 이 작업은 소스/메타데이터/저장소 트리의 정적 감사다. 실제 ONNX 바이너리 재조립·해시 재계산·모델 추론은 수행하지 않았다.

### 최종 분류 기준

- **통과**: 배포 대상 파일에 적용되는 라이선스가 파일 단위 또는 모델 디렉터리 단위로 확인되고, 알려진 충돌이 없음. 배포 시 고지 의무는 별도 이행.
- **조건부 통과**: 허용 라이선스는 확인되지만, 로컬 변환본과 업스트림 원본의 정확한 연결 또는 필수 고지/버전 고정이 빠짐.
- **배포 보류**: 권리 근거가 없거나 라이선스 충돌, 원저작자/원본 계보 불명, 파생 이미지 출처 불명 등 현재 상태로는 배포 근거가 부족함.
- **개발 전용**: 생성/시험 스크립트가 참조하지만 현재 manifest 및 앱 런타임 배포 자산에는 포함되지 않음. 프로덕션에 넣을 때 별도 심사 필요.

### A. 프로덕션 모델 21종 + 공통 모델

| 대상 | 수량 | 분류 | 판단 |
|---|---:|---|---|
| YuNet | 공통 1 | **조건부 통과** | OpenCV Zoo의 YuNet 모델 디렉터리 README가 디렉터리 내 모든 파일을 MIT로 명시하고 LICENSE가 존재한다. 다만 manifest는 `main` URL만 기록하고 immutable commit 및 upstream checksum을 기록하지 않았다. MIT 저작권/허가문 고지와 소스 revision 고정 필요. |
| DCT-Net | 스타일 7 / ONNX 14개 | **배포 보류** | 공식 DCT-Net 프로젝트는 Apache-2.0이지만, 실제 변환 계보는 라이선스 파일이 없는 `ZTMIDGO/Anime`의 TFLite 자산으로 연결된다. 공식 프로젝트 라이선스만으로 제3자 변환본의 가중치 재배포 권리를 대신 입증할 수 없다. |
| AnimeGANv2 | 스타일 3 / ONNX 3개 | **조건부 통과** | upstream 저장소 MIT LICENSE 및 체크포인트 후보가 확인된다. 다만 세 ONNX와 세 체크포인트의 매핑은 정황상 유력한 수준이며 변환 로그/텐서 일치 증명은 없다. 로컬 변환 계보 고정과 MIT 고지 필요. 학습 데이터 권리는 별도 미확인으로 표시하되, 데이터 권리 미확인을 곧바로 모델 라이선스 위반으로 단정하지 않는다. |
| Fast Neural Style | 스타일 5 / ONNX 5개 | **배포 보류** | ONNX Model Zoo README의 BSD-3-Clause 표기와 저장소 최상위 LICENSE의 Apache-2.0 표기가 충돌한다. 각 모델의 스타일 이미지/견본 저작권도 별도 확인되지 않았다. 어느 라이선스가 실제 모델 파일에 적용되는지와 스타일 자산 권리가 정리되기 전에는 배포 보류. |
| 생성형 기본/DreamShaper | 스타일 3 | **조건부 통과** | DreamShaper 8 모델 카드의 CreativeML OpenRAIL-M 및 LCM-LoRA의 OpenRAIL++ 조건을 함께 적용해야 한다. exporter가 immutable revision을 고정하지 않았고 라이선스 전문/모델 출처 고지가 배포 패키지에 없다. |
| 생성형 웹툰/AAM AnyLora | 스타일 1 | **조건부 통과** | CreativeML OpenRAIL-M 모델 카드 확인. LCM-LoRA OpenRAIL++도 결합된다. source revision 미고정 및 재배포 고지 보완 전 조건부. |
| 생성형 애니/Counterfeit | 스타일 1 | **조건부 통과** | CreativeML OpenRAIL-M 모델 카드 확인. LCM-LoRA OpenRAIL++도 결합된다. source revision 미고정 및 재배포 고지 보완 전 조건부. |
| 생성형 3D/Yntec mirror | 스타일 1 | **배포 보류** | 미러 모델 카드의 OpenRAIL-M 표시만 확인된다. 원저작자, 원본 배포처, CivitAI 원본 ID와 미러 파일의 동일성 및 재배포 권한이 입증되지 않았다. |
| T2I-Adapter Canny | 공통 1 | **조건부 통과** | upstream 모델 카드 Apache-2.0 확인. 그러나 exporter 산출 파일명(`hd_gen_adapter_canny*.onnx`)과 manifest 파일명(`hd_gen_adapter.onnx`)이 다르고 rename/producer 기록이 없다. |
| TAESD | encoder/decoder 2 | **조건부 통과** | upstream MIT 확인, export 코드 존재. immutable revision·환경 버전·결과 해시 기록이 빠짐. |
| NSFW classifier | ONNX 1 | **배포 보류** | README의 opennsfw2 MIT 코드와 Yahoo Open-NSFW BSD-2 가중치가 서로 다른 권리 주체다. 현재 저장소에는 ONNX 변환 스크립트, 원본 checkpoint revision/hash, 전처리 변환 기록이 없다. 두 라이선스 고지와 ONNX 생성 계보를 확보하기 전 보류. |
| 스타일/negative embedding | 10개 | **상위 모델에 종속** | 별도 독립 라이선스로 분류하지 않는다. 각 임베딩을 생성한 해당 base checkpoint/text encoder의 라이선스·제한을 상속하는 파생 산출물로 취급한다. 현재 prompt/config 및 source revision 기록이 불완전하다. |

### B. 앱에 포함된 이미지·샘플 자산

| 대상 | 수량 | 분류 | 판단 |
|---|---:|---|---|
| `Resources/Raw/hd/tiles/*.jpg` | 24개 | **배포 보류** | 스타일 타일 23개와 원본 입력 `src_f.jpg`를 확인했다. 문서/생성 스크립트는 샘플 그림이 입력 사진에서 만들어졌음을 시사하지만, 해당 사진의 저작자·라이선스·상업적 앱 배포 허락을 입증하는 기록이 없다. 생성 결과물도 원본 사진의 파생물일 수 있으므로 원본 권리 확인 없이 자동 통과시키지 않는다. |
| `tools/imggen/in/portrait.jpg` | 1개 | **저장소 배포 보류 / 앱 미포함** | 내부 시험 전용 README는 DCT-Net 저장소의 `input.png`를 축소한 파일이라고 명시한다. DCT-Net 코드 라이선스가 예시 인물 사진의 초상권/저작권까지 자동 허가하지 않는다. 앱 런타임에는 포함되지 않지만 공개 Git 저장소에 포함되어 있으므로 원본 이미지 권리 근거를 확보하거나 저장소에서 제거해야 한다. |
| `glam.jpg`, `glamill.jpg` 등 구형 타일 | 2개 | **배포 보류** | 현행 manifest의 21개 모델 스타일에는 속하지 않는 잔존 샘플 이미지다. 출처/권리 문서가 확인되지 않았으므로 현행 UI에서 쓰지 않더라도 공개 저장소 배포 자산으로는 보류. |

### C. 앱 런타임 및 패키지 의존성

| 대상 | 확인 결과 | 분류 |
|---|---|---|
| `Microsoft.ML.OnnxRuntime 1.22.0` | HyperDrawing 조건부 PackageReference 확인. upstream LICENSE MIT. | **통과** — MIT 저작권/허가문 고지 필요. |
| `Newtonsoft.Json 13.0.3` | 앱 공통 PackageReference 확인. upstream LICENSE MIT. | **통과** — MIT 저작권/허가문 고지 필요. |
| .NET MAUI / Microsoft.Extensions 및 AndroidX 계열 | 프로젝트 파일에 직접/플랫폼 PackageReference 존재. | **조건부 통과** — 각 패키지별 라이선스 고지와 실제 restore graph 확인 필요. |
| NuGet 전체 transitive dependency closure | 저장소 트리에서 `packages.lock.json` 또는 동등한 restore lock 산출물을 찾지 못함. | **미완료** — 직접 참조만으로 전이 의존성 전체를 확정할 수 없다. 배포 구성별 restore 결과와 SBOM 생성 필요. |
| Third-party notices | hyper-models 루트에는 README/manifest/model 파일만 있고 통합 LICENSE/NOTICE 파일이 없다. hyper-app에도 HyperDrawing 전용 third-party notices가 확인되지 않는다. | **배포 전 필수 보완** — 각 모델/패키지의 실제 라이선스 전문, 저작권자, 출처, 변경/변환 사실을 한 곳에 모아야 한다. |

### D. 개발·시험 도구에서만 참조되는 추가 모델

다음은 현행 manifest에 포함된 프로덕션 배포 모델이 아니라, `tools/imggen/gen.py`, `gen_models.py`, `img2img.py`의 기본 후보/시험 코드에서 참조되는 항목이다. 따라서 현재 프로덕션 모델 수량에 합산하지 않는다. 다만 해당 스크립트를 실행해 결과물을 만들거나 이 모델을 배포 팩으로 승격할 경우 별도 라이선스·revision·데이터 계보 심사가 필요하다.

- `segmind/SSD-1B`, `latent-consistency/lcm-lora-ssd-1b`
- `Lykon/AnyLoRA`, `Lykon/NeverEnding-Dream`, `Lykon/AbsoluteReality`
- `Meina/MeinaMix_V11`, `stablediffusionapi/toonyou`, `stablediffusionapi/rev-animated`
- `SG161222/Realistic_Vision_V5.1_noVAE`, `nitrosocke/Ghibli-Diffusion`
- `segmind/tiny-sd`, `nota-ai/bk-sdm-tiny-2m`, `ByteDance/Hyper-SD`
- `gsdf/Counterfeit-V2.5`, `Lykon/dreamshaper-8`, `Yntec/3Danimation`

이 후보 목록에 포함된다는 사실은 배포 허가나 라이선스 적합 판정이 아니다. 현재는 **개발 전용 / 프로덕션 사용 금지 상태**로 분류한다.

### E. 구형 설계 문서의 모델 언급

`hyper-container/HYPER-APP/HYPERDRAWING/DESIGN_PROCESS.md`에는 AnimeGANv3, informative-drawings, AdaIN, photo2cartoon, WarpGAN 등 초기 후보가 등장한다. 이는 설계 이력이며 현행 manifest의 21개 스타일 배포 목록과 일치하지 않는다. 해당 문서만으로 현행 앱에 이 모델들이 포함됐다고 판단하지 않는다. 단, 문서의 초기 라이선스 판단을 현재 배포물의 권리 증거로 재사용하지 않는다.

### F. 전체 판정 요약

| 분류 | 대상 |
|---|---|
| **통과** | ONNX Runtime 1.22.0, Newtonsoft.Json 13.0.3 (MIT 고지 조건 이행) |
| **조건부 통과** | YuNet 1, AnimeGANv2 3, DreamShaper 기반 생성형 3, AAM 웹툰 1, Counterfeit 애니 1, T2I-Adapter 1, TAESD 2, MAUI/AndroidX 패키지 |
| **배포 보류** | DCT-Net 7, Fast Neural Style 5, Yntec 3D 1, NSFW ONNX 1, 앱 타일/샘플 이미지 24, 내부 시험 portrait.jpg |
| **개발 전용** | gen.py/gen_models.py/img2img.py에서 참조하는 미승격 후보 모델 |
| **미완료** | NuGet 전이 의존성 전체, 모델 파트 재조립 후 SHA-256 재검증, 라이선스 전문/NOTICE 집계 |

**결론:** 현재 상태를 “21개 스타일 모두 권리 확인 완료”라고 표시하면 안 된다. 명확한 배포 보류 대상은 DCT-Net 7종, Fast Neural Style 5종, 3D 생성형 1종, NSFW ONNX, 출처 미확인 이미지 자산이다. 나머지도 라이선스 고지와 revision/hash 고정이 끝나야 배포 가능 판정으로 승격한다. 이 분류를 기준으로 후속 조치는 미해결 항목을 반복 질문하는 대신, 보류 자산 제거/교체 또는 권리 증빙 추가로 일괄 처리한다.
