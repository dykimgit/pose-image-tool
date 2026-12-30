# 원하는 포즈로 이미지 만드는 도구

[![Colab에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dykimgit/pose-image-tool/blob/main/pose_tool.ipynb)

사람 사진 한 장을 넣으면, 같은 자세를 한 다른 인물을 만들어 줍니다.

| 참조 사진 | 뼈대 (조건) | 결과 |
|---|---|---|
| ![포즈 1 참조](samples/pose_01.png) | ![포즈 1 뼈대](samples/skeleton_01.png) | ![포즈 1 결과](samples/output_01.png) |
| ![포즈 2 참조](samples/pose_02.png) | ![포즈 2 뼈대](samples/skeleton_02.png) | ![포즈 2 결과](samples/output_02.png) |

## 도구 설명
- 참조 사진에서 OpenPose로 관절 18개를 찾아 뼈대 그림을 만듭니다.
- 뼈대 그림을 ComfyUI의 `ReferenceLatent` 노드로 FLUX.2-klein 4B에 참조 이미지로 넣습니다.
- 자세는 사진에서, 인물과 장면은 프롬프트에서 가져옵니다.

## 사용법
1. 위의 Colab 단추를 눌러 `pose_tool.ipynb`를 열고, 런타임을 T4 GPU로 바꿉니다.
2. 셀을 위에서부터 순서대로 실행합니다. 처음에는 모델 약 11GB를 내려받습니다.
3. 내 사진을 쓰려면 포즈 추출 셀에서 `POSE_PHOTO = "upload"`로, 저장 셀에서 `NUMBER = "03"`으로 바꿉니다.

## 테스트 결과
시드 42로 고정했습니다. 맞은 관절은 결과에서 관절을 다시 찾았을 때 참조 위치에서 그림 한 변의 5% 안에 든 개수입니다.

| 실험 | 포즈 | 프롬프트 | 맞은 관절 | 본 것 |
|---|---|---|---|---|
| [A](samples/experiment_A_pose1_worker.png) | 한 팔 들기 | 창고 작업자 | 18/18 | 팔과 다리 위치가 맞고, 손가락 모양은 다름 |
| [B](samples/experiment_B_pose1_astronaut.png) | 한 팔 들기 | 우주인 | 18/18 | 인물과 배경만 바뀜. 왼손이 허리가 아니라 배 앞에 놓임 |
| [C](samples/experiment_C_pose2_worker.png) | 앉기 | 창고 작업자 | 18/18 | 자세는 맞지만 의자 없이 허공에 앉음 |
| [D](samples/experiment_D_nopose_worker.png) | 조건 없음 | 창고 작업자 | 0/18 | 상반신만 크게 나옴 |
| [E](samples/experiment_E_pose2_stool.png) | 앉기 | 창고 작업자 + 나무 의자 | 18/18 | 의자가 생겨 자연스럽게 앉음 |

`output_01`은 A, `output_02`는 E와 같은 그림입니다. 프롬프트 전문은 [prompts.md](prompts.md)에 있습니다.

## 한계
- 뼈대가 손목까지만 있어서 손가락 모양은 참조 사진을 따라가지 않습니다.
- 의자처럼 자세에 필요한 물건은 뼈대에 없으므로 프롬프트에 적어야 합니다.
- 정면을 보는 포즈 2개로만 실험했습니다. 옆모습, 겹친 팔다리, 여러 사람은 시험하지 않았습니다.
- 샘플은 노트와 같은 코드를 RTX 3070 컴퓨터에서 실행해 만들었습니다.

## 출처
- 참조 사진 2장은 실제 인물이 아니라 FLUX.2-klein 4B로 만든 가상 인물입니다. 만든 프롬프트도 prompts.md에 있습니다.
- 출발점: 교안의 [FLUX.2-klein 4B Colab 노트](https://colab.research.google.com/drive/1axPf8sqixd2uksu-6_ZMFdpuU_fWfEPS)
- 사용한 도구: [ComfyUI](https://github.com/comfyanonymous/ComfyUI), [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF), [controlnet-aux](https://github.com/huggingface/controlnet_aux). OpenPose 코드는 비상업 용도로만 쓸 수 있습니다.
