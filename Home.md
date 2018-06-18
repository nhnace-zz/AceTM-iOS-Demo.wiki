## AceCounter+ SDK 가이드 입니다.

* [AceCounter+ 소개](./00.AceCounter+-소개) 
* [설치 가이드](./01.설치-가이드) 
* [API 가이드](./02.API-가이드) 
* [릴리스 노트](./03.릴리스-노트) 
* [FAQ](./99.FAQ) 

## AceCounter+ iOS SDK 소개
* AceCounter+ SDK (ACE SDK, ACE iOS SDK)는 swift를 기반으로 작성된 Dynamic SDK 입니다
* AceCounter+ SDK 는 objective-c에서도 브릿지 헤더파일을 import 해서 사용이 가능합니다.
  * `#import <AceTM/AceTM-Swift.h>`
* SDK 배포시 당시 배포된 최상위 xcode, swift 버전에 한해 앱 리뷰 테스트 까지 통과한 뒤 배포 합니다.
* swift 하위 호환
  * 앱스토어 배포가 가능한 swift 버전만 대응합니다.

## AceCounter+ SDK 사용 가능 환경
* xcode 9.3 이상
* swift 4.1/objective-c
* Internet 연결 가능한 iOS App Project
* Deployment Target 8.0 이상