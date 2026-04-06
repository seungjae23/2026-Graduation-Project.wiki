# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

``` mermaid
sequenceDiagram
    autonumber
    participant S as FastAPI Server (Python)
    participant P1 as 1P (출제자 App: MediaPipe)
    participant P2 as 2P (정답자 App: Player)

    Note over S, P1: [WebSocket 연결] 게임 세션 시작
    S->>P1: 1. [제시어 배정] 랜덤 단어 전송 (예: "사과")
    P1->>P2: 2. [WebRTC] 실시간 수어 영상 송출 시작
    
    Note over P1: On-Device AI (MediaPipe SDK) 상시 가동
    
    loop 실시간 동작 검증 및 좌표 추출
        P1->>P1: 손 관절 좌표 실시간 트래킹
        P1->>P1: 유효 수어 동작 여부 판단 (Abuse 방지)
    end

    Note right of P1: AI가 "사과" 수어 동작 완료를 감지!
    
    P1-->>S: 3. [AI 인증 신호] "정상 동작 완료" 데이터 송신
    S->>P2: 4. [Event] 정답 입력창 활성화 알림

    P2->>S: 5. [정답 제출] "사과" 텍스트 전송
    
    rect rgb(240, 248, 255)
        Note over S: [서버 최종 판정] 배정 단어 vs 2P 입력값 비교
        S->>P1: 6. 최종 결과(정답/오답) 및 점수 갱신
        S->>P2: 6. 최종 결과(정답/오답) 및 점수 갱신
    end