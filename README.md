# Toggle 데스크톱 배포 파일

Toggle 데스크톱 앱의 업데이트 매니페스트와 서명이 있는 공개 저장소다. 압축 파일은 이 저장소의 Releases에 있다. 소스는 비공개다.

- `stable/<대상>/toggle-update.json`(+`.sig`): 운영 앱이 확인하는 매니페스트
- `candidate/<대상>/toggle-update.json`(+`.sig`): 시험 빌드용 매니페스트

`<대상>`은 `macos-arm64`, `windows-x64`다. 매니페스트는 Ed25519로 서명되어 있고, 앱은 서명과 압축 파일의 SHA-256이 맞을 때만 설치한다.
