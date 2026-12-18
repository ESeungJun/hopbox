# hopbox 작업 규칙

맥 전체화면 Space 사이에서 끌어다 놓기·복사가 막히는 불편을 푸는 개인용 macOS 앱(택배상자)이에요. Swift + SwiftPM, Xcode 없이 `./build.sh`(`install` 인자를 주면 `~/Applications/택배상자.app` 에 설치).

- GUI 확인은 사용자 화면에 키 입력을 보내지 않고 화면 밖 창 렌더 시험으로 한다. ⌘V 가 다른 앱(메신저 등)에 들어갈 수 있고, `screencapture` 는 권한 창을 띄운다.
- 상자·앱 아이콘(`Resources/box-closed`·`box-open`·`AppIcon.icns`)은 이미지 생성 도구(Higgsfield gpt_image_2_5)로 만들었다. 바꿀 때 같은 결로 맞춘다.
- README 는 영어 `README.md` + `README.ko.md`, 한 줄 설명은 `영문 · 한글` 꼴.
