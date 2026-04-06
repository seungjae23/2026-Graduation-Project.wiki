## 🛠️ 프로젝트 기술 스택

본 프로젝트는 실시간 AI 수어 인식과 모바일 환경에서의 안정적인 게임 서비스를 목표로 다음과 같은 기술 스택을 채택하였습니다.

### 1. 프론트엔드 (Mobile App)

항목기술용도 및 이유FrameworkFlutter (Dart)단일 코드베이스로 Android/iOS 동시 대응 및 고성능 UI 구현State ManagementRiverpod앱 내 사용자 역할(1P/2P) 및 게임 상태의 실시간 동기화Communicationsocket_io_clientFastAPI 서버와의 실시간 양방향 이벤트 통신Video Streamingflutter_webrtc출제자(1P)의 영상을 정답자(2P)에게 초저지연으로 송출## 💡 기술 선정 핵심 사유 (Key Decisions)

왜 Flutter인가?

Google ML Kit 및 MediaPipe 라이브러리 지원이 강력하며, 유니티보다 가볍고 서비스 앱 구현에 최적화되어 있음.

왜 FastAPI인가?

Python 기반이므로 수어 인식 좌표 분석 알고리즘을 서버 사이드에서 검증하거나 확장할 때 기술적 제약이 없음.

왜 WebRTC인가?

일반적인 스트리밍 방식(HLS 등)은 지연 시간이 5~10초 발생하지만, WebRTC는 0.1초 내외로 실시간 퀴즈 게임에 필수적임.