# 🤟 KSL(Korean Sign Language) AI Intelligence Project

> **한국수어(KSL) 특화 AI 엔진 및 지능형 시스템 연구**

본 프로젝트는 단순한 수어 데이터 나열을 넘어, **Computer Vision**과 **Natural Language Processing(NLP)** 기술을 결합하여 농인과 비농인 사이의 언어 장벽을 공학적으로 해결하는 것을 목표로 합니다.

---

## 🛠️ 공통 핵심 기술 (Core Foundation)
모든 프로젝트 후보는 다음의 기술적 토대 위에서 수행됩니다.
* **Landmark Extraction:** `MediaPipe`를 활용한 실시간 2D/3D 관절 및 안면 포인트 추출.
* **Data Source:** `AI Hub` 한국수어 영상 데이터셋 (KSL) 기반 학습.
* **Processing:** 비디오 프레임 데이터의 벡터화 및 시계열 데이터 전처리.

---

## 📂 AI 중심 프로젝트 후보군 (Select One)

### 1️⃣ [인식] KSL 역방향 검색 엔진 (Video-to-Sign Dictionary)
> **"텍스트가 아닌 '동작'으로 사전의 의미를 찾아내는 지능형 검색 시스템"**

* **AI 도전 과제:** * **Temporal Modeling:** 동작의 흐름을 인식하기 위한 `RNN`, `LSTM` 또는 `GRU` 기반의 시계열 분류.
    * **Sliding Window:** 연속된 영상 속에서 의미 있는 수어 구간을 실시간으로 포착하는 기술.
* **주요 기능:** 카메라 인식 기반 단어 검색, 유사 수어 추천 서비스.
* **포트폴리오 가치:** 실시간 영상 분류 및 최적화 역량 강조.



---

### 2️⃣ [번역] KSL-to-Korean 문법 변환기 (Neural Machine Translation)
> **"수어 단어 나열을 자연스러운 한국어 문장으로 교정하는 AI 번역기"**

* **AI 도전 과제:**
    * **Seq2Seq:** 수어 토큰 시퀀스를 입력받아 한국어 문법에 맞는 텍스트 시퀀스를 생성하는 `Transformer` 아키텍처.
    * **NLP Post-processing:** 조사와 어미가 생략된 수어 특성을 보완하는 한국어 자연어 처리 모델 적용.
* **주요 기능:** 실시간 수어-한국어 문장 번역, 비수지 기호(표정) 기반 문맥 분석.
* **포트폴리오 가치:** 최신 NLP 모델(Transformer, BERT 등) 활용 능력 증명.



---

### 3️⃣ [평가] 실시간 동작 유사도 판별 엔진 (Motion Scoring Engine)
> **"정석 수어와 사용자 동작 간의 수학적 유사도를 분석하는 AI 튜너"**

* **AI 도전 과제:**
    * **DTW (Dynamic Time Warping):** 서로 다른 동작 속도를 정규화하여 프레임 단위로 매칭하는 시간축 정렬 알고리즘.
    * **Vector Similarity:** 3D 공간상의 관절 각도 벡터 간의 `Cosine Similarity` 계산 및 오차 분석.
* **주요 기능:** 수어 학습 피드백 시스템, 동작 정확도 점수화(Gamification).
* **포트폴리오 가치:** 정교한 수학적 알고리즘 설계 및 물리 데이터 분석 역량 강조.



---

## 💻 기술 스택 (Tech Stack)

| Category | Tools & Technologies |
| :--- | :--- |
| **Language** | `Python 3.10+` |
| **AI Framework** | `PyTorch`, `TensorFlow Lite`, `Scikit-learn` |
| **Computer Vision** | `MediaPipe`, `OpenCV` |
| **NLP** | `Hugging Face`, `KoNLPy` |
| **Backend/App** | `FastAPI`, `Flutter` (Option) |

---

## 📅 개발 로드맵 (16 Weeks)

1. **Phase 1 (W1-W4):** AI Hub 데이터 분석 및 MediaPipe 기반 Feature Extraction 파이프라인 구축.
2. **Phase 2 (W5-W8):** 선택 주제별 AI 모델 설계 및 하이퍼파라미터 튜닝.
3. **Phase 3 (W9-W12):** 모델 경량화 및 실시간 추론 속도(FPS) 최적화 테스트.
4. **Phase 4 (W13-W16):** 통합 시스템 구현 및 최종 데모 시연 준비.

---

## 💡 엔지니어링 가치 (Engineering Value)
* 단순한 영상 재생이 아닌 **동작의 데이터화(Vectorization)**를 통한 지능형 판단 수행.
* 한국수어의 언어학적 특성을 이해하고 이를 **신경망 모델**에 반영한 공학적 설계.