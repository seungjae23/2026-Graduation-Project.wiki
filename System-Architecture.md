# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

```mermaid
graph TD
    %% 1. Input & Local Processing (Client Side)
    subgraph Client_Side [Unity Client - Local]
        A[Camera Input] -->|Image Stream| B(MediaPipe Unity Plugin)
        
        subgraph AI_Inference [AI Processing]
            B -->|Keypoint Extraction| C(Sign Recognition Logic)
            C -->|Coordinate Vector| D(Scoring Engine)
            
            subgraph Scoring_Logic [Scoring Module]
                D --- E[ScriptableObject Data]
                D -->|Similarity Calculation| F(Real-time Score)
            end
        end
    end

    %% 2. Transmission & Sync (Network Layer)
    subgraph Network_Layer [Photon Relay Server]
        F -->|Score Sync| G(Networked Variables)
        G -->|State Sync| H(Match & Round Manager)
    end

    %% 3. Output Section (Game Frontend)
    subgraph UI_Output [Game Frontend]
        H -->|Quiz ID| I[3D Avatar Animation]
        F -->|My Score| J(Battle UI)
        G -->|Opponent Score| J
        
        I --> K((Avatar Display))
        J --> L((Score Feedback))
    end

    %% 4. Connection for Opponent
    M[Opponent Client] <-->|UDP/RPC| G