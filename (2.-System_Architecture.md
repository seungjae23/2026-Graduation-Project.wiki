# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

``` mermaid
graph TB
    subgraph "Mobile App (Flutter)"
        direction TB
        UI[Flutter UI/UX<br/>'입력/출력 화면']
        State[State Management<br/>'게임 상태/점수 관리']
        
        subgraph "AI & Media"
            MP[MediaPipe SDK<br/>'손 관절 좌표 추출']
            RTC_C[WebRTC Client<br/>'초저지연 영상 송수신']
        end
    end

    subgraph "Backend Server (FastAPI)"
        direction TB
        WS[WebSocket Manager<br/>'실시간 양방향 통신']
        GM[Game Manager<br/>'매칭/제시어/판정']
        DB[(SQLite / 단어 DB<br/>'퀴즈 & 기록 저장')]
    end

    %% 연결 흐름
    UI <--> State
    State <--> WS
    MP -- "동작 완료 감지" --> State
    RTC_C -- "P2P 영상 스트리밍" --> RTC_C
    
    WS <--> GM
    GM <--> DB

    %% 역할 구분 스타일
    style UI fill:#e1f5fe,stroke:#01579b
    style MP fill:#fff9c4,stroke:#fbc02d
    style GM fill:#e8f5e9,stroke:#2e7d32
    style DB fill:#f3e5f5,stroke:#7b1fa2