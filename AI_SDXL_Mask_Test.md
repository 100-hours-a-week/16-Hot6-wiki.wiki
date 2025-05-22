# Issue 정리

- 각 Object마다 Mask를 처리하면 어색한 문제

<br/>

## Solution

- Object Mask를 부드럽게 처리하는 것이 아닌 각 Object Bounding box로 Mask 처리

|Object Mask|Bounding Box|
|--|--|
|이미지 추가 예정|이미지 추가 예정|

<br/>

## Result

|Object Mask|Bounding Box|
|--|--|
|이전 이미지|이후 이미지|

<br/>

## Other Test
||Test 1|Test 2|Test 3|
|--|--|--|--|
|Origin|![resized_1024](https://github.com/user-attachments/assets/c9920531-5e22-4a1a-aa89-1342c883dcf5)|![resized_1024-2](https://github.com/user-attachments/assets/7c9add97-351a-4c26-abdc-779ab5d94b67)|![resized_1024-3](https://github.com/user-attachments/assets/56e818c7-2298-41dd-803e-a51adabdf6ac)|
|Generated|![inpainted_result_out-7](https://github.com/user-attachments/assets/25b6abfa-199a-465c-b45c-e1055f561a18)|![inpainted_result_out-8](https://github.com/user-attachments/assets/64ce8c81-a925-459e-8615-b0837ddf2355)|![image](https://github.com/user-attachments/assets/c8cfe518-3fcc-4872-9ce7-be0290863614)|

- prompt = "a cozy and stylish desk setup with a potted plant, a sleek wireless charger, a modern desk clock, and a ceramic coffee cup placed naturally, warm ambient lighting, soft shadows, minimalist interior"
- negative_prompt = "blurry, low quality, extra hands, extra monitors, text, logo, watermark, distorted, duplicate items, poorly drawn, bad anatomy, disfigured, overexposed, grainy, frame, cropped"
<br/>

# Next Step

- BLIP 제거
  - Captioning은 Groundino 선에서 가능
  - Label과 Box 좌표 Prompt(GPT-4o에 전달)

- Prompt 수정
  - Prompt에 좌표 넣어보기(e.g. (3, 4)가 모니터인데, 오른쪽에 선인장 넣어줘 등)





