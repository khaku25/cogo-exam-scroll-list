# 15주차 · sample.xml과 스크롤 버튼 · CoGo 60분 실기

CoGo의 `Clone Git Project`에서 Remote URL에 다음 주소를 입력하세요.

`https://github.com/khaku25/cogo-exam-scroll-list.git`

복제한 **저장소 최상위 폴더**가 Android 프로젝트입니다. Local Path에는 휴대폰의 폴더 경로를 지정하세요.

- [60분 시험지 HTML](exam/index.html): 다운로드해서 브라우저로 열면 타이머와 문법 색상을 볼 수 있습니다.
- [완성된 화면 XML](app/src/main/res/layout/activity_main.xml): Java 답안에 맞는 ID를 확인하세요.
- [빈 Java 답안](app/src/main/java/com/example/cogoscroll/MainActivity.java): 여기서 직접 작성하세요.
- [추가 제공 XML](app/src/main/res/layout/sample.xml)

`onCreate` 본문에는 `super.onCreate(savedInstanceState);`와 `setContentView(R.layout.activity_main);` 두 줄만 있습니다. 답안은 포함하지 않았습니다. 초기 프로젝트는 Java 문법상 유효하지만 문제의 기능은 답안 작성 전에는 동작하지 않습니다.

자료 범위: LMS 15주차 ScrollView/LayoutInflater의 sample.xml·inflate·반복 버튼 생성과 10주차 OnClickListener/사용자 생성자 실습을 조합.

Gradle 설정은 앞서 만든 CoGo 시험 프로젝트와 같은 AGP 9.3.1 / Gradle 9.6.1 구성을 사용합니다.
