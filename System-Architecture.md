# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

``` mermaid
sequenceDiagram
    autonumber
    participant S as Node.js Server (Game Manager)
    participant P1 as 1P (출제자: 수어 수행)
    participant P2 as 2P (정답자: 퀴즈 풀이)

    S->>P1: [제시어 배정] 예: "사과" 단어 전송
    P1->>P2: [WebRTC] 실시간 수어 영상 송출 시작
    
    Note over P1: AI Engine (MediaPipe + TF.js) 상시 가동
    
    loop 실시간 동작 검증
        P1->>P1: 손 위치, 관절 좌표 실시간 추출
        P1->>P1: 유효한 수어 동작인지 체크 (Abuse 방지)
    end

    Note right of P1: AI가 "사과" 수어 완료를 감지!
    
    P1-->>S: [AI 인증] "정상적인 수어 동작 완료" 신호 송신
    S->>P2: [입력 활성화] 이제 정답을 입력하세요!

    P2->>S: "사과" 텍스트 입력 및 전송
    
    rect rgb(240, 248, 255)
        Note over S: [최종 판정] 배정된 단어와 2P 입력값 비교
        S->>P1: 결과 알림 (정답/오답) 및 점수 갱신
        S->>P2: 결과 알림 (정답/오답) 및 점수 갱신
    end