# 소개

CvPipeline은 Computer Vision Pipeline의 약자이며 구성 요소에서 복잡한 컴퓨터 비전 작업을 생성하기 위한, 작고 재사용 가능한 OpenPnP상의 클래스 및 유틸리티 모음입니다. CvPipeline은 주로 [[하단 비전]]에서 사용되지만 컴퓨터 비전 작업을 위해 시스템 전체에서 점점 더 많이 사용될 것입니다.

CvPipeline의 일부 기능을 보여주는 짧은 비디오는 다음 사이트에서 확인할 수 있습니다: https://www.youtube.com/watch?v=iUEP0bILAU0

이 작업물은 주로 Karl Lew와 Šimon Fojtů의 FireSight에서 영감을 받았습니다: https://github.com/firepick1/FireSight.

# 구성요소

CvPipeline 묶음 은 CvPipeline 및 CvStage 클래스, CvPipeline Editor GUI 구성 요소 및 실제 컴퓨터 비전 작업을 수행하는 여러 CvStage 구현을 포함합니다. 새로운 CvPipeline으로 직접 실행할 수 있는 독립형 편집기 클래스도 있습니다.

# 작업

CvPipeline은 이미지에서 수행할 작업 목록입니다. 작업은 기본 및 고급 컴퓨터 비전 작업으로 구성됩니다. 순서대로 수행되며 이미지는 일반적으로 각각의 결과로 업데이트됩니다. 이러한 작업을 "스테이지"라고 하며 "스테이지" 목록이 모여 "파이프라인"을 만듭니다.

스테이지는 또한 비영상 데이터를 출력으로 생성할 수 있습니다. 이 데이터는 다음 스테이지 또는 파이프라인의 호출자가 사용할 수 있습니다.

# UI

파이프라인 편집기는 파이프라인이 표시되는 왼쪽과 선택한 스테이지의 결과가 표시되는 오른쪽 두 부분으로 분할됩니다.

![screen shot 2017-04-30 at 11 54 21 am](https://cloud.githubusercontent.com/assets/1182323/25566302/d7566d44-2d9b-11e7-97e6-07328db96843.png)

## 파이프라인

파이프라인 편집기의 왼쪽은 위쪽(파이프라인 단계)과 아래쪽(선택한 파이프라인 단계의 속성) 반으로 다시한번 분할됩니다. 위쪽에서 파이프라인 스테이지 추가/제거/순서 재지정을 할 수 있고, 아래쪽 절반에서 선택한 파이프라인 단계에 대한 속성을 편집할 수 있습니다.

각 파이프라인 단계에는 각 CvPipeline에 대해 고유해야 하는 이름이 있으므로 이후 파이프라인 단계에서 이전 파이프라인 단계의 결과를 사용할 수 있습니다.

## 결과 출력

파이프라인 편집기 오른쪽에서 생성된 결과 이미지와 추가 데이터를 볼 수 있습니다. 이미지 위에 마우스를 놓으면 마우스 커서의 픽셀 좌표와 픽셀 색상이 RGB 및 HSB로 표시됩니다.
You can view the resulting image and any additional data that was produced on the right side of the pipeline editor. Mousing over the image will display the pixel coordinates of the mouse cursor and the pixel colors in RGB and HSB.

# 편집기 실행

You can use the pipeline editor within OpenPnP wherever you see an "Edit Pipeline" button. You can also launch it standalone for creating pipelines outside of OpenPnP. To do that you need Java installed.

1. Go to the OpenPnP install directory on the command line.
2. Run `java -cp openpnp-gui-0.0.1-alpha-SNAPSHOT.jar org.openpnp.vision.pipeline.ui.StandaloneEditor`

The standalone pipeline editor has one additional leftmost panel for quickly choosing input images for an `imageRead` stage, with just a single mouse click or an `up` or `down` keypress.

# Stage Documentation

## Note to Contributors
**Instead of adding basic documentation here, please add annotations to the source code and submit a pull request. This allows the documentation to be viewed in the editor. For an example, see [BlurGaussian](https://github.com/openpnp/openpnp/blob/develop/src/main/java/org/openpnp/vision/pipeline/stages/BlurGaussian.java) and the [Stage](https://github.com/openpnp/openpnp/blob/develop/src/main/java/org/openpnp/vision/pipeline/Stage.java) and [Property](https://github.com/openpnp/openpnp/blob/develop/src/main/java/org/openpnp/vision/pipeline/Property.java) annotations. Existing documentation that was here has been moved to the stages.**

## Normalize
On color images it does RGB Max algorithm, removes shadow and looses color information.
```
R = R/(R+G+B)
G = G/(R+G+B)
B = B/(R+G+B)
```

## SimpleBlobDetector
Actually it detects black circles, anything other don't work.

## ScriptRun
Example:
```
var Result = Packages.org.openpnp.vision.pipeline.CvStage.Result;
var result = new Result(pipeline.getWorkingImage(), "I am a model object");
result;
```

# FAQ