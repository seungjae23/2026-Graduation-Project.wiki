# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

``` mermaid
sequenceDiagram
    participant S as Node.js Server (Game Manager)
    participant P1 as 1P (출제자 - Browser)
    participant P2 as 2P (정답자 - Browser)

    Note over S, P2: 1. 게임 매칭 및 시작
    S->>P1: [제시어 배정] 랜덤 단어 전송
    
    Note over P1, P2: 2. 실시간 중계 및 인식
    P1->>P2: [WebRTC] 웹캠 영상 실시간 송출
    P1->>P1: [MediaPipe] 수어 동작 분석 및 감지

    Note over P1, S: 3. 동작 완료 신호
    P1-->>S: "수어 동작 완료" 알림

    Note over P2, S: 4. 정답 입력
    P2->>S: 2P가 입력한 정답값 전송

    Note over S, P2: 5. 최종 판정
    S->>S: [서버 판정] 처음 배정 제시어 == 2P 입력값 비교
    S->>P1: 최종 결과 및 점수 공유
    S->>P2: 최종 결과 및 점수 공유