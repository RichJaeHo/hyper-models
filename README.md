# hyper-models

하이퍼드로잉(사진 → 그림) 앱이 내려받아 쓰는 AI 모델 파일. 앱은 `manifest.json` 의 목록(파일·크기·SHA-256)대로 받고, 받은 뒤 SHA-256 을 확인한다.

- 받는 주소: `https://github.com/RichJaeHo/hyper-models/raw/main/models/<파일 이름>`
- 모든 모델은 ONNX(ONNX Runtime CPU 로 실행). 큰 가중치는 fp16 으로 저장하고 Cast 로 fp32 로 바꿔 쓴다(파일 크기 절반, 결과 동일).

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

## 예정
- 생성형(DreamShaper 8 + LCM-LoRA, int8) 고급 팩 — 파일이 커서(약 0.9GB) 나눠 올릴 예정. CreativeML OpenRAIL-M(사용 제한 조항 있음).

## 주의
- 각 모델의 라이선스는 원 저장소를 따른다. DCT-Net 가중치는 공식 배포(ModelScope)가 아닌 공개 변환본(ZTMIDGO/Anime)에서 변환했다 — 출시 전 공식 파일로 교체·확인 예정.
- fast-neural-style 의 화풍 원본 그림(candy·mosaic·pointilism·rain princess) 권리는 따로 확인 필요.
