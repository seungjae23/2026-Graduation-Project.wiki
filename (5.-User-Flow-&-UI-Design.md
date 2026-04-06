``` mermaid
sequenceDiagram
    autonumber
    participant S as Server 
    participant P1 as 1P 
    participant P2 as 2P 

    Note over S, P1:  게임 세션 연결 및 매칭 완료
    S->>P1: 1. [제시어 배정] 예: "사과" 단어 전송
    P1->>P2: 2.  실시간 수어 영상 송출 시작
    
    Note over P1: 클라이언트 측 MediaPipe 좌표 추출 및 분석
    
    loop 실시간 동작 검증
        P1->>P1: 손 관절 좌표 트래킹 및 수어 일치율 계산
    end

    Note right of P1: AI가 "사과" 수어 완료를 판정!
    
    P1-->>S: 3.  "정상적인 수어 동작 완료" 신호 송신
    S->>P2: 4. [Event] "수어 완료! 정답을 입력하세요" (입력창 활성화)
    
    P2->>S: 5. [정답 제출] "사과" 텍스트 입력 및 전송
    
    rect rgb(240, 248, 255)
        Note over S: [최종 판정] 배정된 단어와 2P 입력값 비교
        S->>P1: 6. 결과 알림 (정답/오답) 및 스코어 갱신
        S->>P2: 6. 결과 알림 (정답/오답) 및 스코어 갱신
    end