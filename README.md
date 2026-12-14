# hyper-models

하이퍼드로잉(사진 → 그림) 앱이 내려받아 쓰는 AI 모델 파일 저장소입니다. 앱은 `manifest.json`의 파일 목록·크기·SHA-256을 기준으로 다운로드하고, 수신 후 해시를 검증합니다.

- 다운로드 경로: `https://github.com/RichJaeHo/hyper-models/raw/main/models/<파일 이름>`
- 스타일 변환 모델은 ONNX 형식이며, 생성형 팩은 ONNX 모델·임베딩 바이너리(`.bin`)·분할 파일(`.partNN`)을 함께 사용합니다.
- 큰 가중치는 fp16 또는 모델별 양자화 형식으로 저장합니다. 각 모델의 입력·출력 계약과 변환 과정은 아래 출처·변환 항목을 따릅니다.

## 저장소 구조
- `manifest.json`: 앱 다운로드 목록, 파일 크기 및 SHA-256 메타데이터
- `models/`: 스타일 변환 및 생성형 팩의 모델·임베딩 파일

이 저장소는 모델 파일 배포 전용이며 현재 GitHub Actions 워크플로는 없습니다. 모델 목록·파일을 바꿀 때는 앱의 manifest 처리 코드와 SHA-256 검증 흐름을 함께 확인해야 합니다.

## 스타일 모델
| id | 이름 | 원본 모델 | 라이선스 | 크기 | 파일 |
|---|---|---|---|---|---|
| `anime` | 애니 캐릭터 | DCT-Net (menyifang/DCT-Net) | Apache-2.0 | 6.8MB | `hd_dct_anime_bg.onnx`, `hd_dct_anime_h.onnx` |
| `3d` | 3D 캐릭터 | DCT-Net (menyifang/DCT-Net) | Apache-2.0 | 6.8MB | `hd_dct_3d_bg.onnx`, `hd_dct_3d_h.onnx` |
| `handdrawn` | 손그림 | DCT-Net (menyifang/DCT-Net) | Apache-2.0 | 6.8MB | `hd_dct_handdrawn_bg.onnx`, `hd_dct_handdrawn_h.onnx` |
| `design` | 동화 일러스트 | DCT-Net (menyifang/DCT-Net) | Apache-2.0 | 6.8MB | `hd_dct_design_bg.onnx`, `hd_dct_design_h.onnx` |
| `illustration` | 일러스트 | DCT-Net (menyifang/DCT-Net) | Apache-2.0 | 6.8MB | `hd_dct_illustration_bg.onnx`, `hd_dct_illustration_h.onnx` |
| `artstyle` | 펜 일러스트 | DCT-Net (menyifang/DCT-Net) | Apache-2.0 | 6.8MB | `hd_dct_artstyle_bg.onnx`, `hd_dct_artstyle_h.onnx` |
| `sketch` | 스케치 | DCT-Net (menyifang/DCT-Net) | Apache-2.0 | 6.8MB | `hd_dct_sketch_bg.onnx`, `hd_dct_sketch_h.onnx` |
| `facepaint` | 소프트 페인팅 | AnimeGANv2 (bryandlee/animegan2-pytorch) | MIT | 4.1MB | `hd_facepaint.onnx` |
| `facepaint_v1` | 또렷한 페인팅 | AnimeGANv2 (bryandlee/animegan2-pytorch) | MIT | 4.1MB | `hd_facepaint_v1.onnx` |
| `celeba` | 웹툰 페인팅 | AnimeGANv2 (bryandlee/animegan2-pytorch) | MIT | 4.1MB | `hd_celeba.onnx` |
| `candy` | 팝아트 | fast-neural-style (onnx/models, pytorch/examples) | BSD-3-Clause | 3.2MB | `hd_fns_candy.onnx` |
| `mosaic` | 스테인드글라스 | fast-neural-style (onnx/models, pytorch/examples) | BSD-3-Clause | 3.2MB | `hd_fns_mosaic.onnx` |
| `udnie` | 추상화 | fast-neural-style (onnx/models, pytorch/examples) | BSD-3-Clause | 3.2MB | `hd_fns_udnie.onnx` |
| `pointilism` | 점묘화 | fast-neural-style (onnx/models, pytorch/examples) | BSD-3-Clause | 3.2MB | `hd_fns_pointilism.onnx` |
| `rain` | 레인 프린세스 | fast-neural-style (onnx/models, pytorch/examples) | BSD-3-Clause | 3.2MB | `hd_fns_rain.onnx` |

공통: `hd_yunet.onnx` — 얼굴 찾기 YuNet (OpenCV Zoo, MIT).

## 출처·변환
- **DCT-Net (menyifang/DCT-Net)** (Apache-2.0) — https://github.com/menyifang/DCT-Net
  - TFLite(ZTMIDGO/Anime 변환본) → ONNX opset13, 가중치 fp16 저장. 배경 모델 입력 [720,720,3] BGR 0~255 / 얼굴 모델 [288,288,3]. 출력 [1,H,W,3] BGR -1~1
- **AnimeGANv2 (bryandlee/animegan2-pytorch)** (MIT) — https://github.com/bryandlee/animegan2-pytorch
  - PyTorch → ONNX(torch 없이 직접), 가중치 fp16 저장. 입력·출력 [1,3,H,W] RGB -1~1, 크기 자유
- **fast-neural-style (onnx/models, pytorch/examples)** (BSD-3-Clause) — https://github.com/onnx/models/tree/main/validated/vision/style_transfer/fast_neural_style
  - 입력 크기 자유로 고침, 가중치 fp16 저장. 입력·출력 [1,3,H,W] RGB 0~255

## 생성형 팩 (pack = `gen`, 램 8GB 이상)
| id | 이름 | 화풍 임베딩 |
|---|---|---|
| `gen_webtoon` | 웹툰 | `hd_gen_webtoon.bin` |
| `gen_semireal` | 반실사 화보 | `hd_gen_semireal.bin` |
| `gen_anime` | 애니 | `hd_gen_anime.bin` |
| `gen_watercolor` | 수채화 | `hd_gen_watercolor.bin` |
| `gen_oil` | 유화 | `hd_gen_oil.bin` |
| `gen_3d` | 3D 캐릭터 | `hd_gen_3d.bin` |

공통(팩 하나로 받음, 합계 약 886MB):
- `hd_gen_unet.onnx` (863MB) — DreamShaper 8 + LCM-LoRA 합친 UNet, ONNX int8 동적 양자화. GitHub 파일 한도(100MB) 때문에 `hd_gen_unet.onnx.part00`~`part09`(95MB씩)로 나눔 → 앱이 받아 이어 붙이고 전체 SHA-256 확인. 입력 sample [1,4,h,w], timestep [1], encoder_hidden_states [1,77,768].
- `hd_gen_taesd_enc.onnx` / `hd_gen_taesd_dec.onnx` — TAESD(madebyollin/taesd, MIT) 인코더·디코더. 이미지 [-1,1] ↔ 잠재(배율 1.0).
- `hd_nsfw.onnx` — 노출 판정 opennsfw2(bhky/opennsfw2, MIT · Yahoo open_nsfw 가중치 BSD-2). 입력 NHWC [1,224,224,3] BGR − [104,117,123], 출력 [안전, 노출]. 앱은 0.7 넘으면 그림을 버림.
- `hd_gen_*.bin` — CLIP 텍스트 임베딩 [1,77,768] float32. 화풍 문구 끝에 ", fully clothed, modest outfit, same clothes as the photo". `hd_gen_neg.bin` = 금지어(노출) 임베딩(CFG 시험용, 앱은 아직 안 씀).
- 계산: LCM 4스텝(guidance 1), 강도 0.25~0.8(앱 슬라이더). 만든 방법: hyper-app `tools/imggen/gen_export.py`(러너 워크플로 gen-export).
- 라이선스: DreamShaper 8 / SD1.5 = CreativeML OpenRAIL-M(사용 제한 조항 — 앱 안에 고지 필요), LCM-LoRA = OpenRAIL++.

## 주의
- 각 모델의 라이선스는 원 저장소를 따른다. DCT-Net 가중치는 공식 배포(ModelScope)가 아닌 공개 변환본(ZTMIDGO/Anime)에서 변환했다 — 출시 전 공식 파일로 교체·확인 예정.
- fast-neural-style 의 화풍 원본 그림(candy·mosaic·pointilism·rain princess) 권리는 따로 확인 필요.

## 생성형 팩 v2 (2026-12-10, manifest v3)
- `hd_gen_unet_a.onnx` (863MB, 조각 part00~09) — 같은 UNet 에 윤곽 어댑터 특징 입력 4개(`adapter_0..3`: [1,320,h,w] [1,640,h/2,w/2] [1,1280,h/4,w/4] [1,1280,h/8,w/8])를 더함. 0 을 넣으면 예전과 같음. 예전 `hd_gen_unet.onnx` 조각은 지움.
- `hd_gen_adapter.onnx` (74MB) — T2I-Adapter canny (TencentARC/t2iadapter_canny_sd15v2, Apache-2.0), int8. 입력 cond [1,1,H,W] 0/1 윤곽(Canny: 가우시안 σ1.4 → 소벨 L1 → 문턱 50/100), 출력 특징 4개.
- `hd_gen_neg.bin` — 금지어(노출) 임베딩. 앱이 앞 절반 단계에 CFG 2.0 으로 씀(옷 유지).
- `hd_gen_*.bin` — 문구 다시 만듦: 여성 편향 낱말(pretty face·big eyes·cute 등) 뺌, 끝에 ", same person, same hairstyle, fully clothed, modest outfit, same clothes as the photo".
- 앱 설정(v413): 강도 0.25~0.65, 4스텝, 윤곽 ×1.0 을 앞 2스텝에만, 긴 변 512 비율 유지(64 배수로 가장자리 채움 후 잘라냄). 만든 곳: hyper-app `tools/imggen/gen_adapter.py`, `gen_embed.py`.

## 생성형 화풍 전용 팩 (2026-12-10, manifest v4)
생성형을 4개 팩으로 나눔. 공통 파일(`hd_gen_adapter.onnx`, `hd_gen_taesd_enc/dec.onnx`, `hd_nsfw.onnx`)은 한 번만 받음.
| 팩 | 스타일 | 엔진(UNet int8 + LCM-LoRA + 어댑터 입력) | 원 모델 · 라이선스 |
|---|---|---|---|
| `gen` 기본 | 반실사·수채화·유화 | `hd_gen_unet_a.onnx` | DreamShaper 8 (Lykon) · OpenRAIL-M |
| `gen_toon` 웹툰 | 웹툰 | `hd_gen_unet_aam.onnx` | AAM AnyLora AnimeMix (Lykon) · OpenRAIL-M |
| `gen_ani` 애니 | 애니 | `hd_gen_unet_cf.onnx` | Counterfeit V2.5 (gsdf) · OpenRAIL-M |
| `gen_3d` 3D | 3D 캐릭터 | `hd_gen_unet_3da.onnx` | 3D Animation Diffusion (Lykon, HF 사본 Yntec/3Danimation) · OpenRAIL-M |

- 각 엔진 863MB → 95MB 조각 10개(`.partNN`). 금지어 임베딩은 엔진마다(`hd_gen_neg_{aam,cf,3da}.bin`), 화풍 임베딩도 그 모델의 글자 인코더로 만듦.
- MeinaMix 는 '돈 버는 생성 서비스 금지' 추가 조항이 있어 넣지 않음.
- 만든 곳: hyper-app `tools/imggen/gen_pack.py`(가지 gen-test).
