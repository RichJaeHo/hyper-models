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
