# 얼굴 스티커 필터

웹캠 영상에서 얼굴과 눈을 찾아 동물 귀와 코 스티커를 실시간으로 붙이는 프로그램입니다. 2023년 오픈소스 수업의 개인 프로젝트입니다.

- **기술:** C++, OpenCV (Haar Cascade)

![토끼, 여우, 스티커 없음을 차례로 바꾸는 화면](docs/demo.gif)

## 기능

- **실시간 합성:** 얼굴 크기에 맞춰 스티커 크기를 바꾸고, PNG의 투명도를 반영해 자연스럽게 겹칩니다.
- **스티커 바꾸기:** 화면을 클릭할 때마다 토끼 → 여우 → 없음 순서로 바뀝니다.
- **종료:** `Esc`

## 동작 과정

1. `CascadeClassifier`로 프레임에서 얼굴을 찾습니다.
2. 얼굴 영역 안에서만 눈을 찾습니다.
3. 눈이 얼굴 중심의 왼쪽인지 오른쪽인지 보고 양쪽 귀를, 얼굴 아래쪽에 코를 배치합니다.
4. 픽셀마다 알파 값을 가중치로 배경과 스티커를 섞습니다(`overlayImage`).

## 실행

Visual Studio에서 `opencv_1115.sln`을 엽니다. `1.cpp`에 있는 Haar Cascade 경로(`E:/opencv/...`, 두 군데)와 프로젝트의 OpenCV 경로를 자신의 환경에 맞게 바꿉니다.

Linux에서는 경로를 바꾼 뒤 이렇게 빌드합니다.

```bash
g++ 1.cpp -o face_sticker -I/usr/include/opencv4 \
  -lopencv_core -lopencv_imgproc -lopencv_imgcodecs \
  -lopencv_highgui -lopencv_objdetect -lopencv_videoio
./face_sticker
```

## 한계

- 눈을 찾지 못하면 스티커도 나타나지 않습니다. 고개를 돌리거나 안경을 쓰면 잘 놓칩니다.
- 스티커 위치를 고정된 픽셀 값으로 보정해서, 카메라와의 거리에 따라 조금씩 어긋납니다.
- 프레임마다 분류기 파일을 다시 읽습니다. 한 번만 읽도록 바꾸면 더 빨라집니다.
