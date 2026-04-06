# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

``` mermaid
graph TD
    subgraph Client_1P [1P: 출제자 - Browser]
        A1[Webcam Stream] --> B1[MediaPipe / TF.js]
        B1 --> C1{수어/지문자 인식}
        C1 --> D1[좌표 및 결과 데이터]
    end

    subgraph Central_Server [Node.js Backend]
        S1[Matching System] --- S2[Socket.io Server]
        S2 --- S3[Game Logic / Quiz Manager]
    end

    subgraph Client_2P [2P: 정답자 - Browser]
        D2[정답 입력 UI] --> E2[정답 확인]
        F2[WebRTC Video View]
    end

    %% Communication Flows
    D1 -- "인식 결과 전송" --> S2
    S2 -- "게임 상태 업데이트" --> D2
    A1 -- "실시간 영상 송출 (WebRTC)" --> F2
    S1 -- "매칭 완료 및 단어 배정" --> Client_1P