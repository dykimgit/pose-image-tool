# 테스트에 쓴 프롬프트 모음

모두 시드 42, 1024x1024, 4스텝, cfg 1.0, euler, simple로 만들었습니다.

## 1. 자동으로 뒤에 붙는 문장 (포즈 조건을 쓸 때)
```
The person's body pose exactly matches the OpenPose skeleton in image 1, full body in frame, no skeleton lines
```

## 2. 실험 프롬프트

**A, C, D와 포즈 03~07: 창고 작업자** (D는 포즈 조건과 1번 문장 없이 사용)
```
a warehouse worker wearing an orange safety vest and a white hard hat, in a bright warehouse with tall shelves, photorealistic
```

**B: 우주인**
```
an astronaut in a white space suit on the surface of the moon, photorealistic
```

**E: 창고 작업자 + 나무 의자**
```
a warehouse worker wearing an orange safety vest and a white hard hat, sitting on a wooden stool, in a bright warehouse with tall shelves, photorealistic
```

**포즈 04 + 의자와 팔짱**
```
a warehouse worker wearing an orange safety vest and a white hard hat, sitting and leaning with folded arms on a tall wooden stool in front of the body, in a bright warehouse with tall shelves, photorealistic
```

**포즈 07 + 점프**
```
a warehouse worker wearing an orange safety vest and a white hard hat, jumping in the air with both feet off the ground, in a bright warehouse with tall shelves, photorealistic
```

## 3. 참조 사진을 만든 프롬프트 (포즈 조건 없이 글로만)

pose_03부터 pose_07까지는 Gemini로 따로 만든 사진입니다.

**pose_01: 한 팔 들기**
```
Full body studio photograph of a woman in a plain white t-shirt, blue jeans and sneakers standing facing the camera, her right arm raised high above her head waving, her left hand on her hip, plain light gray background, entire body visible from head to feet, no occlusion, soft even lighting, photorealistic
```

**pose_02: 앉기**
```
Full body studio photograph of a man in a plain gray t-shirt, black pants and sneakers sitting on a simple wooden stool facing the camera, both hands resting on his knees, feet apart on the floor, plain light gray background, entire body visible from head to feet, no occlusion, soft even lighting, photorealistic
```
