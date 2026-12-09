복지관 입장체크 - 안드로이드 앱 프로젝트

[방법 1] Android Studio (가장 쉬움)
 1. Android Studio 설치 후 이 폴더를 'Open'
 2. (선택) 인터넷 없이 쓰려면 아래 파일을 app/src/main/assets/ 에 넣기
    https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js  (파일명 xlsx.full.min.js)
 3. 메뉴 Build > Build APK(s) → app/build/outputs/apk/debug/app-debug.apk
 4. 태블릿에 APK를 옮겨 설치 (설정에서 '출처를 알 수 없는 앱 설치' 허용)

[방법 2] GitHub Actions
 이 폴더를 GitHub 저장소에 올리면 Actions 탭에서 APK가 자동 생성됩니다 (엑셀 도구도 자동 포함).

저장 위치: 태블릿의 '다운로드/복지관' 폴더 (자동 저장·수동 저장 모두)
