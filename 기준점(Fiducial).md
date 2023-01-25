## Fiducial에 대해

Fiducial (또는 fiduciary mark)은 설계자가 특별히 PCB에 배치하는 작은 식별자로, PnP 머신 및 기타 프로세스들이 알려진 기준점에 보드를 시각적으로 정렬하도록 도와줍니다. 대량 생산을 목적으로 설계된 일반적인 PCB에는 최소 3개의 기준점이 있으며 더 많을 수도 있습니다.

Fiducial은 일반적으로 PCB에 blank spot이라고 하는 빈 영역으로 둘러싸인 빈 동판 지점을 남겨 두는 것으로 생성됩니다. 이렇게 하면 컴퓨터 비전 알고리즘이 쉽게 식별할 수 있는 밝고 반짝이는 표시가 PCB에 생성됩니다. 가장 일반적인 표시는 2mm keepout으로 둘러싸인 1mm 원입니다.

## OpenPnP에서 Fiducial

OpenPnP는 2개 또는 3개의 Fiducial을 사용하여 기계 베드에서 PCB의 위치를 감지할 수 있습니다. 이를 통해 작업 설정 중이나 작업 실행 중에 자동화되고 정확한 보드 위치를 찾을 수 있습니다. 2개의 Fiducial이 감지되면 OpenPnP는 PCB의 위치와 회전을 결정할 수 있습니다. 3개 이상이 감지되면 최상의 3개를 사용하여 PCB의 위치, 회전, 배율 및 절단을 결정합니다. 일반적으로 3개 이상을 사용하면 2개만 사용하는 것보다 더 나은 결과를 얻을 수 있습니다. OpenPnP의 Fiducial은 Fiducial의 모양을 지정하는 공간이 있는 패키지로 정의됩니다. 예를 들어, 1mm 원형 기준점은 단순히 100% 원형률을 가진 1x1mm 패드를 포함하는 풋프린트입니다.

## Fiducial 패키지 생성

이 프로세스는 사용하는 fiducial 유형별로 한 번만 수행하면 됩니다.

1. 패키지 탭에서 기존 패키지를 선택하거나 신규 생성합니다.
2. 창 오른쪽에 Footprint 탭이 표시되어야 합니다. 이것을 선택하면 Footprint 편집기가 표시됩니다.
3. Body Width 및 Body Length를 0으로 설정하고 Units를 Fiducial 단위로 설정합니다.
4. 추가 버튼을 ![](https://rawgit.com/openpnp/openpnp/develop/src/main/resources/icons/general-add.svg)을 클릭하여 새 패드를 추가합니다. Fiducial에는 일반적으로 하나의 패드만 있습니다.
5. 패드의 이름을 원하는 대로 설정합니다. 나는 일반적으로 "1"을 사용합니다.
6. Pad의 X 및 Y 위치를 0으로 설정하고 Width 및 Length를 Fiducial의 직경으로 설정합니다. Fidicual이 둥근 경우 Roundness를 100%로 설정합니다. 예를 들어, 1mm 원형 기준점은 X = 0, Y = 0, 너비 = 1, 길이 = 1, 진원도 = 100%로 정의됩니다.
7. Parts 탭으로 이동하여 Fiducial을 나타내는 새 부품을 만듭니다. 이것은 보드의 Fiducial을 나타내기 위해 placements에 할당할 부품입니다. 패키지를 생성한 fiducial 패키지로 설정합니다.

## 기판에서 Fiducial 사용하기

Fiducial 부품, 패키지 및 풋프린트를 정의했다면 사용할 준비가 된 것입니다. 해당 부품을 보드의 모든 placement에 할당하고 배치 유형을 Fiducial로 설정할 수 있습니다. 이것은 OpenPnP에게 필요한 fiducial 작업에 대해 이 placement를 고려하도록 지시합니다. 최소 두 개 이상의 fiducial을 placements상에 설정해야 합니다.

fiducial 사용에 대한 추가 정보는 fiducial 사용 방법을 보여주는 이 비디오 자습서를 시청하십시오: https://www.youtube.com/watch?v=xvmdvTroZj8

## Troubleshooting

If OpenPnP is not finding your fiducials, try the following:

1. Make sure you have set the Units Per Pixel values for your camera. A quick way to test this is to right click the camera view, turn on the Ruler Reticle and see if it matches a ruler placed on the machine.
2. Use solder wick to put a thin coating of solder on the fiducial. This will give it a matte finish that can more easily be seen by the machine vision, compared to the reflective finish that is sometimes present on pads straight from manufacture.
3. On HASL boards, try roughing up the fiducial with an eraser to remove the gloss.
4. Make sure that the fiducial is within a certain distance from where it is expected to be; by now this distance is hardcoded to **5 mm**. This prevents from locking to something in the camera view which is recognized as fiducial, but really isn't.
5. Don't set a **body** width and length for fiducials, leave them 0.  You only need the pad definition.
6. Change the log level to DEBUG or TRACE. See https://github.com/openpnp/openpnp/wiki/FAQ#how-do-i-turn-on-debug-logging for more information.
7. Restart OpenPnP and try to run your fidicual check again.
8. After you run it there will be a new directory in your `.openpnp` [directory](https://github.com/openpnp/openpnp/wiki/FAQ#where-are-configuration-and-log-files-located) called `openpnp/org.openpnp.vision.pipeline.stages.ImageWriteDebug` and under that directory will be some images. The images show the process of trying to find the fiducials.

  If you understand computer vision a bit, take a look at the images and see if you can find any problems. Common problems are lighting and template size related. If it doesn't help, please post your images to [the OpenPnP mailing list](http://groups.google.com/group/openpnp) and someone will try to help.

