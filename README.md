# 원하는 포즈로 이미지 만드는 도구

[![Colab에서 열기](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dykimgit/pose-image-tool/blob/main/pose_tool.ipynb)

사람 사진 한 장을 넣으면, 같은 자세를 한 다른 인물을 만들어 줍니다.

| 참조 사진 | 뼈대 (조건) | 결과 |
|---|---|---|
| ![포즈 1 참조](samples/pose_01.png) | ![포즈 1 뼈대](samples/skeleton_01.png) | ![포즈 1 결과](samples/output_01.png) |
| ![포즈 2 참조](samples/pose_02.png) | ![포즈 2 뼈대](samples/skeleton_02.png) | ![포즈 2 결과](samples/output_02.png) |
| ![포즈 3 참조](samples/pose_03.png) | ![포즈 3 뼈대](samples/skeleton_03.png) | ![포즈 3 결과](samples/output_03.png) |

## 도구 설명
- 참조 사진에서 OpenPose로 관절 18개를 찾아 뼈대 그림을 만듭니다.
- 뼈대 그림을 ComfyUI의 `ReferenceLatent` 노드로 FLUX.2-klein 4B에 참조 이미지로 넣습니다.
- 자세는 사진에서, 인물과 장면은 프롬프트에서 가져옵니다.

## 사용법
1. 위의 Colab 단추를 눌러 `pose_tool.ipynb`를 열고, 런타임을 T4 GPU로 바꿉니다.
2. 셀을 위에서부터 순서대로 실행합니다. 처음에는 모델 약 11GB를 내려받습니다.
3. 내 사진을 쓰려면 포즈 추출 셀에서 `POSE_PHOTO = "upload"`로, 저장 셀에서 `NUMBER = "08"`으로 바꿉니다.

## 테스트 결과
시드 42로 고정했습니다. 맞은 관절은 결과에서 관절을 다시 찾았을 때 참조 위치에서 그림 한 변의 5% 안에 든 개수입니다.

### 실험 1. 프롬프트와 포즈를 하나씩 바꾸기

| 실험 | 포즈 | 프롬프트 | 맞은 관절 | 본 것 |
|---|---|---|---|---|
| [A](samples/experiment_A_pose1_worker.png) | 한 팔 들기 | 창고 작업자 | 18/18 | 팔과 다리 위치가 맞고, 손가락 모양은 다름 |
| [B](samples/experiment_B_pose1_astronaut.png) | 한 팔 들기 | 우주인 | 18/18 | 인물과 배경만 바뀜. 왼손이 허리가 아니라 배 앞에 놓임 |
| [C](samples/experiment_C_pose2_worker.png) | 앉기 | 창고 작업자 | 18/18 | 자세는 맞지만 의자 없이 허공에 앉음 |
| [D](samples/experiment_D_nopose_worker.png) | 조건 없음 | 창고 작업자 | 0/18 | 상반신만 크게 나옴 |
| [E](samples/experiment_E_pose2_stool.png) | 앉기 | 창고 작업자 + 나무 의자 | 18/18 | 의자가 생겨 자연스럽게 앉음 |

### 실험 2. 같은 프롬프트(창고 작업자), 포즈 5가지

| 참조 | 결과 | 맞은 관절 | 본 것 |
|---|---|---|---|
| [03 한 다리 들기](samples/pose_03.png) | [output_03](samples/output_03.png) | 18/18 | 기울어진 몸과 든 다리까지 맞음 |
| [04 팔짱 끼고 앉기](samples/pose_04.png) | [output_04](samples/output_04.png) | 16/18 | 의자가 없고 팔짱 대신 두 손을 모아 쥠 |
| [05 쪼그려 앉기](samples/pose_05.png) | [output_05](samples/output_05.png) | 18/18 | 자세는 맞고 손가락 모양은 다름 |
| [06 주먹 뻗기](samples/pose_06.png) | [output_06](samples/output_06.png) | 18/18 | 뻗은 주먹이 위로 굽힌 팔과 손가락질로 바뀜 |
| [07 뛰어오르기](samples/pose_07.png) | [output_07](samples/output_07.png) | 17/18 | 두 발이 땅에 닿음 |

프롬프트에 의자와 팔짱을 적자 [04](samples/experiment_pose04_extra.png)가, 점프를 적자 [07](samples/experiment_pose07_extra.png)이 18/18이 됐습니다.

`output_01`은 A, `output_02`는 E와 같은 그림입니다. 프롬프트 전문은 [prompts.md](prompts.md)에 있습니다.

## 한계
- 뼈대가 손목까지만 있어서 손가락 모양은 참조 사진을 따라가지 않습니다.
- 의자나 점프처럼 뼈대에 없는 것은 프롬프트에 적어야 합니다.
- 카메라 쪽으로 뻗은 팔은 짧게 접힌 팔로 잘못 나올 수 있습니다. 관절 점수는 평면 위치만 재서 이 차이를 잡지 못합니다.
- 포즈 7개를 시드 하나로 실험했습니다. 완전한 옆모습과 뒷모습, 여러 사람은 시험하지 않았습니다.
- 샘플은 노트와 같은 코드를 RTX 3070 컴퓨터에서 실행해 만들었습니다.

## 출처
- 참조 사진 7장은 모두 AI로 만든 가상 인물입니다. pose_01과 02는 FLUX.2-klein 4B로(프롬프트는 prompts.md에 있음), pose_03부터 07은 Gemini로 만들었습니다.
- 출발점: 교안의 [FLUX.2-klein 4B Colab 노트](https://colab.research.google.com/drive/1axPf8sqixd2uksu-6_ZMFdpuU_fWfEPS)
- 사용한 도구: [ComfyUI](https://github.com/comfyanonymous/ComfyUI), [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF), [controlnet-aux](https://github.com/huggingface/controlnet_aux). OpenPose 코드는 비상업 용도로만 쓸 수 있습니다.
