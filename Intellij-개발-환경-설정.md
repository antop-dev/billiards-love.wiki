## Encoding

Settings - Editor - File Encodings

모두 `UTF-8`로 선택. `Transparent native-to-ascii conversion` 체크

![](https://i.imgur.com/o3ednZB.png)

## Tasks + GitHub Issue

GitHub 이슈 기반의 브랜치 개발을 지원한다.

Settings - Tools - Tasks - Servers 

`+` 버튼 클릭 후 GitHub 선택

![](https://i.imgur.com/Rx6zh2I.png)

정보 입력 후 `Create API token` 버튼 클릭 - GitHub 사이트에서 로그인

![](https://i.imgur.com/Kmk5y13.png)

이 후에 GitHub Issue 기반으로 테스크(및 브랜치)를 생성하여 개발한다. (Shift + Alt + T)

![](https://i.imgur.com/qbCdKgB.png)

## Newline at end of file

[No Newline at End of File](https://thoughtbot.com/blog/no-newline-at-end-of-file)

Settings - Editor - General

`Ensure every saved file ends with a line break` 체크

![](https://i.imgur.com/oFm278B.png)

## Lombok

Lombok 플러그인 설처

![](https://i.imgur.com/PNNHm6E.png)

Settings - Build, Execution, Deployment - Compiler - Annotation Processors

`Enable annotation processing` 체크

![](https://i.imgur.com/KqWDLGX.png)

## File encoding

Intellij 에서 `UTF-8`로 개발된 프로그램 실행 시 로그가 깨져 나온다면 설정한다.

Help - Edit Custom VM Options

![](https://i.imgur.com/k2oZKLK.png)

하단에 아래와 같이 추가

```
-Dfile.encoding=UTF-8
```

## Disable import *

같은 패키지의 클래스들을 특정 갯수 이상 import 하게 되면 `*`로 묶어주는 기능이 있는데 이 기능을 사용하지 않는다.

Settings - Code Style - Java

* `Class count to use import with '*'` 값을 `999`로 설정
* `Names count to use static import with '*'` 값을 `999`로 설정

![](https://i.imgur.com/lwnmbU8.png)