## ImageRead 스테이지

![image](https://user-images.githubusercontent.com/9963310/156917949-f338f79a-fbb9-4f62-bef8-828a4702abdd.png)

이미지를 **file** 속성에서 지정된 대로 읽습니다.

**colorSpace**는 파이프라인에서 색상 정보를 처리하는 방법을 나타냅니다.

다른 유저/기계/카메라에서 미리 캡쳐한 이미지로 용이하게 테스트 하기 위해, ImageRead 스테이지는 카메라 캡쳐 이미지를 에뮬레이션을 시도 할 수 있습니다.

**handleAsCaptured**, if enabled, handles the loaded image as if captured by our own camera. The image resolution and aspect ratio is adapted, and if information is present, the image is also scaled to our own camera Units per Pixel. Any pixel coordinates obtained from the image are therefore correctly interpreted, as they would from our own camera captured images. The converted image is also registered as the pipeline captured image.

Images are scaled, cropped and/or extended with black borders, as needed. 

The Units per Pixel information is given in a `upp.txt` file which must reside side-by-side with the image file. The `upp.txt` simply contains the horizontal (X) and vertical (Y) UPP millimeter values, separated by a space. This is the convention, as adopted in the [openpnp-test-images](https://github.com/openpnp/openpnp-test-images) repository for user test images.
