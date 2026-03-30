# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

```mermaid
graph TD
    %% 1. Input & Local Processing (Client Side)
    subgraph "Client (Unity App)"
        A["Camera Input (FHD / WebCam)"] -->|"Image Stream"| B("MediaPipe Unity Plugin")
        
        subgraph "AI Inference"
            B -->|"Keypoint Extraction (x,y,z)"| C("Sign Recognition Logic")
            C -->|"Local Keypoint Data"| D("Scoring Engine")
            
            subgraph "Scoring System"
                D -->|"Reference Data"| E{"ScriptableObject (Correct Answers)"}
                D -->|"Similarity Calculation (Cosine Similarity)"| F("Real-time Score")
            }
        end
    end

    %% 2. Transmission & Sync (Network Layer)
    subgraph "Photon Relay Server"
        F -->|"Score Sync (Fast)"| G("Networked Variables")
        G -->|"State Sync"| H("State Management (Round / Quiz)")
    end

    %% 3. Output Section (Game Frontend)
    subgraph "Game Frontend (Unity UI/3D)"
        H -->|"Quiz ID"| I["3D Avatar Animation"]
        F -->|"My Score"| J("Score UI")
        G -->|"Opponent Score"| J
        
        I -->|"Animation Output"| K("Avatar Display")
        J -->|"Feedback Output"| L("Score Display")
    end

    %% 4. Data Flow for Opponent
    subgraph "Client B (Opponent)"
        M("Opponent Input & AI") -.->|"Score Sync (UDP)"| G
        G -.->|"State Sync"| M
    end