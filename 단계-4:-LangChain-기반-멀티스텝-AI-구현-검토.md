**제출 항목:**

- LangChain이나 유사 프레임워크를 활용하여 설계한 AI 추론 흐름도 (체인의 각 단계와 작동 방식 설명).
- 체인 내에서 사용된 도구나 외부 리소스(예: 위키백과 검색, 계산기 API 등)가 있다면 무엇을 어떻게 활용했는지 명시.
- 실제 구현한 코드의 일부 (프롬프트 구성 또는 LangChain 체인 정의 부분 등) 또는 의사코드.
- 서비스를 위해 멀티스텝 체인을 도입한 경우, **그에 따른 장점** (예: 답변 정확도 향상, 복잡한 작업 자동화 등)과 **서비스 기능과의 연관성**에 대한 설명.
- 체인을 도입하지 않기로 한 경우, **현재 단일 단계 모델 호출로도 서비스 요구를 충족할 수 있는 근거**와, 향후 필요 시 어떻게 확장할 수 있을지에 대한 언급.

## 1. LangChain 체인 설계: 각 단계와 작동 방식

```scss
[사용자 입력: TIL + 난이도]
      ↓
[1단계] TIL 임베딩 (Embedding model: BGM3)
      ↓
[2단계] 벡터 검색 (Qdrant) → 유사 면접 질문 1~3개 추출
      ↓
[3단계] 답변 생성 (LLM: Mistral-7B) → TIL + 유사 질문 기반 답변 생성
      ↓
[최종 응답: {유사 질문, 답변}]

```

---

## 2. 체인 내 사용 도구 및 외부 리소스

| 단계             | 사용 도구                               | 설명 |
|------------------|-----------------------------------------|------|
| **TIL 임베딩**     | `BGM3` (`intfloat/bgm3`)                | 입력된 TIL을 벡터로 변환 |
| **유사 질문 검색** | `Qdrant` 벡터 DB                        | 사전에 저장된 면접 질문 벡터들과 유사도 비교 |
| **답변 생성**      | `Mistral-7B` + `LangChain` `LLMChain`   | 검색된 질문 + TIL로 정교한 답변 생성 |
| **체인 구성**      | `LangChain`                             | 전체 흐름을 하나의 체인으로 연결 및 관리 |

> ❗ **면접 질문 데이터**는 사전 수집/정제되어 Qdrant에 저장됨 (예: GitHub, 블로그, 공공 데이터)

---

## 3. LangChain 체인 정의 코드 (의사코드)

```python
# 모델 준비
embedding_model = SentenceTransformer("intfloat/bgm3")
mistral_llm = HuggingFacePipeline(pipeline=mistral_pipe)

# 검색기 설정
retriever = Qdrant(
    collection_name="interview_questions",
    embedding_function=embedding_model
)

# 답변 생성 체인 구성
answer_prompt = PromptTemplate(
    input_variables=["question", "til"],
    template=answer_prompt_template
)
answer_chain = LLMChain(llm=mistral_llm, prompt=answer_prompt)

# 전체 체인 실행 흐름
def generate_response(til, difficulty):
    retrieved_docs = retriever.similarity_search(til, k=3)  # TIL을 기준으로 검색
    responses = []
    for doc in retrieved_docs:
        question = doc.payload["question"]
        answer = answer_chain.run(question=question, til=til)
        responses.append({"question": question, "answer": answer})
    return responses
```

---

## 4.단일 모델 호출 방식이 부족한 이유

- 단일 호출로는 "TIL과 유사한 질문"이라는 검색 기능이 빠짐

- 생성 모델에 질문까지 맡기면 정확한 난이도/문맥 반영 어려움

- 추후 서비스 확장(예: 기술 태그 분류, 사용자 프로필 기반 추천 등)에 유연하지 않음

