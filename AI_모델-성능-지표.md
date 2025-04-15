# 기존 모델 성능 지표
## 개요
|모델명|이미지 해상도|처리속도|VRAM|
|------|-------|----|----|
|DALL-E3|1024x1024|unknown|unknown|
|DeepSeek Janus Pro 7b|768x768|4.2s (5장에 약 21s)|약 40GB|
|Stable Diffusion v1.5|1024x1024|3s|약 11GB|
|Stable Diffusion v2.1|1024x1024|3s|약 11GB|
|Stable Diffusion XL|1024x1024|8s||

# 식별된 성능 분석 내용
## 1. DALL-E3
![IMG_1205](https://github.com/user-attachments/assets/269a21f3-4699-408f-a09e-13073fb4b143)

### prompt
Given this desk photo, generate a realistic image by compositing a desk setup that aesthetically matches and complements the existing environment

### negative prompt
blurry, low resolution, distorted, deformed, people, human, cartoon, anime, painting, clutter, messy background, bad lighting, duplicate, twin, cloned

### result

## 2. DeepSeek Janus Pro 7b

### Janus Pro는 img to img가 안된다는 단점이 있음
### 따라서 image + prompt가 아닌 img to txt -> txt to img 형태로 fine tuning 이전 성능 테스트

![IMG_1205](https://github.com/user-attachments/assets/269a21f3-4699-408f-a09e-13073fb4b143)
### prompt
explain details

### result
This image depicts a workspace setup with a focus on visual content and technology. Here are the details:

1. **Primary Display**:
   - There is a large monitor mounted on a stand, displaying a forest scene with tall redwood trees. The time on the screen is 2:55.

2. **Secondary Display**:
   - A laptop is placed on the desk, and its screen is displaying the same forest scene as the larger monitor.

3. **Cables and Accessories**:
   - Several cables are connected to the laptop, possibly for power, data transfer, or peripherals.
   - There is a small device with a blue button on the desk, which might be a USB hub or a small external hard drive.

4. **Work Environment**:
   - The workspace appears to be in an office or a lab setting, with other desks and chairs visible in the background.
   - There are people working in the background, indicating a collaborative or professional environment.

5. **Signage**:
   - A sign on the desk reads "Please do not touch the screens," suggesting that the screens are sensitive or important.

The setup seems to be designed for monitoring or analyzing visual content, possibly for research, development, or quality assurance purposes.

### image generate prompt

### result
|1|2|3|4|5|
|--|--|--|--|--|
|![image-3](https://github.com/user-attachments/assets/a68937e8-afcc-4e42-bde8-d8060c463c76)|![image-4](https://github.com/user-attachments/assets/3d1ab932-2c8e-444a-a297-83674afd397e)|![image-5](https://github.com/user-attachments/assets/5efe7a66-02bd-4496-97a5-728cc9291de8)|![image-6](https://github.com/user-attachments/assets/8d819032-92e3-4253-ac07-d4fa55850f6b)|![image-7](https://github.com/user-attachments/assets/55687ded-7e22-4eef-9c62-128f08fd992a)|


![ChatGPT Image 2025년 4월 10일 오전 09_06_37](https://github.com/user-attachments/assets/de48bf4c-1c9b-497c-b423-69d4392e7636)
### prompt
explain details

### result
The image depicts a modern workspace setup with a focus on productivity and comfort. Here are the details:

1. **Monitor and Laptop**:
   - There is a large monitor mounted on a stand above a laptop. Both display the same image of a serene forest with tall redwood trees.
   - The laptop is placed on a black mouse pad, and it is connected to the monitor via a cable.

2. **Lighting**:
   - A desk lamp with an adjustable arm is positioned to the left of the monitor. The lamp provides focused lighting, which is beneficial for tasks requiring attention to detail.

3. **Charging and Power**:
   - A power adapter is plugged into the laptop, indicating it is being charged.
   - There is a power strip on the desk, which likely accommodates multiple devices.

4. **Plant**:
   - A small potted plant is placed on the right side of the desk, adding a touch of greenery to the workspace.

5. **Clock**:
   - The time displayed on the laptop is 8:56, which could be the current time or a reminder.

6. **Workspace Setup**:
   - The desk is organized, with essential items like the laptop, monitor, lamp, and plant within easy reach.
   - The setup suggests a focus on both functionality and aesthetics, creating a pleasant and efficient working environment.

This setup is ideal for someone who needs to work for extended periods, requiring good lighting, a comfortable keyboard, and a touch of nature to stay motivated.

### image generate prompt

### result
|1|2|3|4|5|
|--|--|--|--|--|
|![image-8](https://github.com/user-attachments/assets/dca531b0-f822-464c-91b7-1b61fdda3c96)|![image-9](https://github.com/user-attachments/assets/57406165-387a-4af8-a9aa-ccc3c9cbec44)|![image-10](https://github.com/user-attachments/assets/5a9ded0e-497f-475c-81bd-75674e0ec2f6)|![image-11](https://github.com/user-attachments/assets/acb9c54a-fa92-42c8-b8a5-205a41bb673c)|![image-12](https://github.com/user-attachments/assets/8d85cdac-7232-40ca-84fe-23401c3176a0)|

### image generate prompt
"A clean, modern desk setup in a bright open office, with a large LG monitor displaying "
"a forest wallpaper and a MacBook beneath it. Add a minimalist LED desk lamp on the left, "
"a sleek wireless charger pad beside the laptop, and all cables neatly organized and hidden. "
"The scene should feel calm, tidy, and professional, with natural lighting and no clutter."

|1|2|3|4|5|
|--|--|--|--|--|
|![image-13](https://github.com/user-attachments/assets/9fb509dc-6e73-4b23-939d-664838b5498c)|![image-14](https://github.com/user-attachments/assets/396c1f8b-5d29-4285-9863-c7b783521716)|![image-15](https://github.com/user-attachments/assets/997b0581-c198-4962-9fe7-66047b70a7ce)|![image-16](https://github.com/user-attachments/assets/04b705ce-bfdb-4a8d-81d7-96f756665530)|![image-17](https://github.com/user-attachments/assets/49b772dd-a2dd-4a71-bf6d-a1c7d92812d7)

## 3. Stable Diffusion v1.5

### prompt
Given this desk photo, generate a realistic image by compositing a desk setup that aesthetically matches and complements the existing environment

### negative prompt
blurry, low resolution, distorted, deformed, people, human, cartoon, anime, painting, clutter, messy background, bad lighting, duplicate, twin, cloned

### result
|1|2|
|--|--|
|![output_img2img](https://github.com/user-attachments/assets/72680fdb-3552-4025-b9ae-47324f35a794)|![output_img2img-2](https://github.com/user-attachments/assets/0a113c3e-5434-412a-945d-f07b9435370f)|


## 4. Stable Diffusion v2.1

### prompt
Given this desk photo, generate a realistic image by compositing a desk setup that aesthetically matches and complements the existing environment

### negative prompt
blurry, low resolution, distorted, deformed, people, human, cartoon, anime, painting, clutter, messy background, bad lighting, duplicate, twin, cloned

|1|2|3|4|5|
|--|--|--|--|--|
|![output_stable_diffusion_v2 1_1](https://github.com/user-attachments/assets/7301c935-425c-49d2-af48-804d1ddac8ed)|![output_stable_diffusion_v2 1_1-2](https://github.com/user-attachments/assets/555e5675-49ea-482c-a8ff-f5670fb8f79f)|![output_stable_diffusion_v2 1_1-3](https://github.com/user-attachments/assets/bc8e6b6b-e572-4b13-a27b-e41a2a7e3880)|![output_stable_diffusion_v2 1_1-4](https://github.com/user-attachments/assets/f024085f-7e66-4d6a-afff-631261e85670)|![output_stable_diffusion_v2 1_1-5](https://github.com/user-attachments/assets/645a3c80-0607-4944-8b9e-36456849a32f)|

## 5. Stable Diffusion XL

### prompt
"A clean, modern desk setup in a bright open office, with a large LG monitor displaying "
"a forest wallpaper and a MacBook beneath it. Add a minimalist LED desk lamp on the left, "
"a sleek wireless charger pad beside the laptop, and all cables neatly organized and hidden. "
"The scene should feel calm, tidy, and professional, with natural lighting and no clutter."

### negative prompt
"blurry, low resolution, distorted, clutter, people, human, cartoon, overexposed, deformed, text"

### result
![sdxl_desk_result](https://github.com/user-attachments/assets/c852bba7-4b92-4df6-b595-394cbe689d22)
