# 설치

## 테이프 스트립 방향

ReferenceStripFeeder에 참조 구멍과 두 번째 구멍을 수동으로 또는 자동 설정을 사용하여 설정할 때 SMT 테이프에서 사용되는 표준에 따라 참조 구멍과 두 번째 구멍 또는 부품을 선택해야 합니다. 기본적으로 이것은 참조 구멍이 이동 방향의 첫 번째 부품에서 2mm 떨어진 첫 번째 구멍이어야 함을 의미합니다.

Reference Strip Feeder의 경우 '이동 방향'과 '공급 방향'이 혼동됩니다. 아무 것도 공급되지 않고 테이프가 위치에 고정되어 있기 때문입니다.
부품 왼쪽에 구멍이 있는 경우 테이프를 수직으로 배치하면 이동 방향이 위에서 아래로, 북쪽에서 남쪽으로 이동합니다. 부품의 오른쪽에 구멍이 있는 경우 이동 방향은 아래에서 위로, 남쪽에서 북쪽으로 이동합니다.
부품 하단에 구멍이 있는 경우 테이프를 수평으로 배치하면 이동 방향이 왼쪽에서 오른쪽, 서쪽에서 동쪽으로 이동합니다. 부품 상단에 구멍이 있는 경우 이동 방향은 오른쪽에서 왼쪽, 동쪽에서 서쪽입니다.
테이프는 테이블의 모든 방향에 있을 수 있지만 테이프를 따라 이동하는 방향은 항상 이 규칙을 따릅니다. 자세한 내용은 아래 이미지를 참조하십시오:

![strip feeder orientation](https://user-images.githubusercontent.com/3868450/34457250-6b69f62a-edab-11e7-8030-0eeed21a9692.png)

## CvPipeline

CvPipeline을 사용자 지정하여 카메라 이미지를 정리하여 인식을 개선할 수 있습니다. 피드 구성에서 파이프라인 편집을 클릭하여 파이프라인을 구성할 수 있습니다.

테이프의 feeding circle을 감지하기 위해 "DetectFixedCirclesHough"를 선택합니다 - 그러나 올바른 원을 찾지 못하면 카메라의 픽셀당 단위가 잘못 설정되어 있거나 먼저 카메라 이미지를 추가로 정리해야 합니다.

피더 설정 마법사에서 스트립 피더 구멍 디버그 색상은 다음과 같습니다:

* 빨간색은 발견된 구멍입니다.
* 주황색은 거리 검사를 통과했지만 라인 검사를 통과하지 못한 구멍입니다. **
* 파란색은 라인 검사를 통과했지만 불필요한 것으로 간주되는 구멍입니다. **
* 녹색은 모든 검사를 통과했으며 양호한 것으로 간주됩니다.

** - 설치 마법사가 시작될 때 Alt/Option을 누르고 있을 때만 표시됩니다.

## Z 및 픽업 높이

스트립 피더에서 부품을 들어올릴 때, OpenPnP는 노즐을 첫 번째 기준 홀에 지정된 Z 값으로 내립니다. 두 번째 기준 홀의 Z 값은 무시됩니다.

## 테이프 회전
올바른 각도를 고려하여 부품을 픽업하려면 "Rotation in Tape"에서 설정해야 합니다.

**Rotation in Tape** 설정은 피더/테이프의 방향에 관계없이 테이프의 방향에 따라 해석해야 합니다.

다음과 같이 진행하세요:

1. E-CAD **라이브러리* 내부에 그려진 부품 패키지/풋프린트의 **neutral** 수직 방향을 확인합니다.
1. ⚠ **라이브러리**에 있는지 다시 한번 확인하고 프로젝트 PCB의 부품을 **보지 마세요**. 이것은 **neutral이 아닙니다!**
1. 핀 1, 극성, 양극 등의 방향을 확인합니다.
   이것이 부품의 0°입니다.

   ![library part](https://user-images.githubusercontent.com/9963310/173001959-d0b8e036-c73d-4e39-99ec-589f6b16d32c.png)

1. 스프로킷 구멍이 위를 보도록 테이프를 봅니다.
   이것은 0° 테이프 방향입니다(EIA-481 산업 표준).
1. 테이프 포켓 내부에서 부품이 어떻게 회전하는지 확인합니다, (1)의 수직 방향에서 상대적입니다. 양의 회전은 시계 반대 방향으로, 음의 회전은 시계 반대 방향으로 진행됩니다.
   이것은 **Rotation in Tape** 입니다.

   ![Rotation in Tape](https://user-images.githubusercontent.com/9963310/173055769-d776d177-b013-498e-8371-d631e43f1bb4.png)

1. Our example has a 90° clockwise rotation from its upright orientation in (1), so the correct **Rotation in Tape** is -90°. 
1. ⚠ If your OpenPnP versions is older than 2022-06-10 (check Help/About), the meaning of this rotation was not yet conformant to the EIA-481 industry standard. Add 90° to **Rotation in Tape**, if you have an older Version! And don't worry, the **Rotation in Tape** will be automatically adjusted when you upgrade to a newer OpenPnP version, later.


## Video Tutorials

* Strip Feeder Auto Setup: https://www.youtube.com/watch?v=Fs-SwSq5AZw

# Troubleshooting

## "Unable to locate reference hole. End of strip?" 

This error usually occurs when the strip feeder vision system cannot find the next tape hole. The most common causes of this problem are incorrect units per pixel settings on the camera and poor lighting.

See https://github.com/openpnp/openpnp/wiki/Setup-and-Calibration_General-Camera-Setup#set-units-per-pixel to set and verify the units per pixel settings and make sure your camera is getting enough light. There should be strong contrast between the tape itself and the holes. The feeders CvPipeline can be adjusted to help address issues with your particular setup of camera and lighting, however in general it's best to start with a good hardware setup.

A good way to check that your units per pixel settings are correct is to right click the camera view and turn on the following options:
* Reticle -> Fiducial
* Reticle -> Options -> Units -> Millimeters
* Reticle -> Options -> Shape -> Circle
* Reticle -> Options -> Size -> 1.5

With these settings you should see a small circle appear in the camera view. This is a 1.5mm circle. If you line this circle up with a tape hole it should appear exactly the same size. If it doesn't, you need to adjust your units per pixels settings.