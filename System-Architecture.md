# 🏗️ System Architecture

본 프로젝트의 데이터 흐름과 시스템 구성도입니다.

```mermaid
graph TD
    %% 1. Input Section
    subgraph "Input Layer (Mobile App)"
        A["Camera App (FHD / OpenCV)"] -->|"Image Stream"| B("Flutter App UI")
    
        subgraph "Client-Side Processing"
            B -->|"Frame Data"| C("MediaPipe")
            C -->|"Keypoint Extraction (x,y,z)"| D("JSON Data")
        end
    end

    %% 2. Transmission Section
    D -->|"Coordinate Vector (Fast)"| E("FastAPI Server")

    %% 3. Intelligence Section
    subgraph "AI Engine (Backend)"
        E -->|"Tensor Input"| F("AI Model")
        
        subgraph "Sign Recognition"
            F -->|"Sequence Modeling (PyTorch)"| G("KSL Token Sequence")
        end
        
        subgraph "Post-Processing"
            G -->|"Token Translation"| H("KoNLPy / NLP Module")
            H -->|"Grammar Correction"| I("Natural Korean Sentence")
        end
    end

    %% 4. Output Section
    I -->|"Translation Result"| E
    E -->|"API Response"| B
    B -->|"Display & Feedback"| B

    %% 5. MLOps Pathway (Optional)
    subgraph "MLOps"
        J("Dataset AI Hub KSL") -->|"Training"| K("PC-Based Model Training")
        K -->|"TFLite Quantization"| L("Lightweight Model")
        L -->|"On-Device Deployment"| B
    end