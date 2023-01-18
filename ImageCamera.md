ImageCamera는 비디오 스트림이 아닌 정적 이미지에서 프레임을 렌더링하는 가상 카메라입니다. OpenPnP와 함께 제공되는 데모 구성에 사용됩니다.

다음 단계에 따라 표시되는 이미지를 변경할 수 있습니다:

1. PCB CAD에서 보드 이미지를 내보냅니다. .png가 가장 좋지만 대부분의 확장자에서 작동합니다. 고해상도로 export 하세요 - 600 DPI를 사용 했던것 같습니다.
2. OpenPnP에서 Machine Settings -> Heads -> Cameras -> ImageCamera -> Device Settings로 이동하고 Browse를 클릭하여 내보낸 이미지를 찾습니다.
3. Machine Settings -> Heads -> Cameras -> ImageCamera -> General Configuration으로 이동하고 다음 공식을 사용하여 Pixel X 및 Y당 단위를 내보낸 이미지의 DPI로 업데이트합니다. XY = 1 / DPI * 25.4.
4. OpenPnP를 재시작하세요.
