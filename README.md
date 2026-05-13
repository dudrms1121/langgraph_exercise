# LangGraph 기반 운동 추천 멀티 에이전트 시스템

## 1. 실습 소개

이 실습은 LangGraph와 Ollama LLM을 활용하여 사용자의 건강 관련 질문을 분석하고, 상태에 맞는 운동을 추천하는 멀티 에이전트 실습입니다.

예시 질문은 다음과 같습니다.

```python
query = "체력이 안좋고, 살이 계속 찌는데 어떤 운동을 할까?"
```

시스템은 사용자의 질문을 분석하여 증상 또는 문제 상황을 추출하고, 그에 맞는 운동 후보를 추천한 뒤 최종 답변을 생성합니다.

---

## 2. 멀티 에이전트 구조

본 실습은 총 3개의 에이전트로 구성됩니다.

| 에이전트 | 역할 |
|---|---|
| Extractor Agent | 사용자 질문에서 증상 또는 문제 상황 추출 |
| Matcher Agent | 추출된 증상에 맞는 운동 후보 생성 |
| Answer Agent | 증상과 운동 후보를 바탕으로 최종 답변 생성 |

전체 흐름은 다음과 같습니다.

```text
START → extractor → matcher → answer → END
```

---

## 3. 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 | Python |
| 프레임워크 | LangGraph |
| LLM 연결 | LangChain |
| LLM 실행 | Ollama |
| 사용 모델 | exaone3.5:2.4b |

---

## 4. LangGraph 구조

LangGraph를 사용하여 각 에이전트가 순차적으로 실행되도록 구성했습니다.

<img width="108" height="432" alt="image" src="https://github.com/user-attachments/assets/cf2be249-35d6-4ae1-b3e9-4b444a8e8f5d" />

---

## 5. 실행 결과

### 5.1 추출된 증상

사용자 질문에서 핵심 문제 상황을 추출합니다.

<img width="161" height="43" alt="image" src="https://github.com/user-attachments/assets/3571d4c9-3d53-449c-baba-e2a28acdfca8" />


---

### 5.2 추천 운동 후보

추출된 증상을 바탕으로 운동 후보를 생성합니다.

<img width="928" height="45" alt="image" src="https://github.com/user-attachments/assets/9670c300-0f3a-4d61-a351-ab173282ad4a" />


---

### 5.3 최종 응답

추천 운동 후보를 바탕으로 사용자가 이해하기 쉬운 답변을 생성합니다.

<img width="1062" height="596" alt="image" src="https://github.com/user-attachments/assets/1877903f-aac1-4814-9bf9-f4137a140f2e" />


