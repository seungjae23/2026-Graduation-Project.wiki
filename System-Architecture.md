# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

``` mermaid
graph TD
    subgraph Client_1P [1P: 출제자 - Browser]
        A1[Webcam Stream] --> B1[MediaPipe / TF.js]
        B1 --> C1[동작 인식 및 완료 감지]
        C1 --> D1[동작 완료 신호 송신]
    end

    subgraph Central_Server [Node.js Backend]
        S1[Matching System] --- S2[Socket.io Server]
        S2 --- S3[Game Manager: 정답 관리 및 판정]
    end

    subgraph Client_2P [2P: 정답자 - Browser]
        D2[정답 입력 UI] --> E2[입력값 전송]
        F2[WebRTC Video View]
    end

    %% Communication Flows
    S3 -- "1. 랜덤 제시어 배정" --> Client_1P
    A1 -- "2. 실시간 영상 송출 (WebRTC)" --> F2
    D1 -- "3. 동작 완료 알림" --> S2
    E2 -- "4. 정답 입력값 전송" --> S2
    S2 -- "5. 최종 판정 및 점수 공유" --> Client_1P & Client_2P