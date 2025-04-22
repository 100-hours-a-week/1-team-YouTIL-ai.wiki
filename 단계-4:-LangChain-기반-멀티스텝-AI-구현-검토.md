**제출 항목:**

- LangChain이나 유사 프레임워크를 활용하여 설계한 AI 추론 흐름도 (체인의 각 단계와 작동 방식 설명).
- 체인 내에서 사용된 도구나 외부 리소스(예: 위키백과 검색, 계산기 API 등)가 있다면 무엇을 어떻게 활용했는지 명시.
- 실제 구현한 코드의 일부 (프롬프트 구성 또는 LangChain 체인 정의 부분 등) 또는 의사코드.
- 서비스를 위해 멀티스텝 체인을 도입한 경우, **그에 따른 장점** (예: 답변 정확도 향상, 복잡한 작업 자동화 등)과 **서비스 기능과의 연관성**에 대한 설명.
- 체인을 도입하지 않기로 한 경우, **현재 단일 단계 모델 호출로도 서비스 요구를 충족할 수 있는 근거**와, 향후 필요 시 어떻게 확장할 수 있을지에 대한 언급.

<h2 data-start="154" data-end="185" class="">📌 LangChain 기반 AI 추론 흐름도 설계</h2>
<h3 data-start="187" data-end="200" class="">🔧 서비스 맥락</h3>
<ul data-start="201" data-end="324">
<li data-start="201" data-end="235" class="">
<p data-start="203" data-end="235" class="">사용자 요청: <code data-start="211" data-end="235">오늘 학습한 TIL 내용 + 난이도 요청</code></p>
</li>
<li data-start="236" data-end="279" class="">
<p data-start="238" data-end="279" class="">처리 목표: 해당 TIL 기반 <strong data-start="255" data-end="279">맞춤형 면접 질문 + 예상 답변 생성</strong></p>
</li>
<li data-start="280" data-end="324" class="">
<p data-start="282" data-end="324" class="">다단계 추론 필요: 단순 모델 호출로는 맥락 고려가 부족 → 체인 방식 적합</p>
</li>
</ul>
<hr data-start="326" data-end="329" class="">
<h2 data-start="331" data-end="348" class="">🔄 AI 추론 체인 구성</h2>
<h3 data-start="350" data-end="410" class="">✅ 체인 유형: <strong data-start="363" data-end="410">Retrieval-Augmented QA Chain (Custom Chain)</strong></h3>
<pre class="overflow-visible!" data-start="412" data-end="681"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">plaintext</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-plaintext"><span><span>1단계: Input Parser
└─ 사용자의 JSON 입력에서 TIL, 날짜, 난이도 등 필드 추출

2단계: Question Generator
└─ 프롬프트 기반 모델 호출 → TIL 기반 면접 질문 생성 (난이도 반영)

3단계: Retriever (Qdrant)
└─ 생성된 질문을 벡터화 → Qdrant에서 유사 질문/문맥 검색

4단계: Answer Composer
└─ 검색된 유사 질문 + 원 TIL을 조건으로 → 모델이 예상 답변 생성
</span></span></code></div></div></pre>
<hr data-start="683" data-end="686" class="">
<h2 data-start="688" data-end="704" class="">⚙️ 각 단계 상세 설명</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

단계 | 구성 요소 | 설명
-- | -- | --
Input Parser | Pydantic + LangChain tool | JSON 구조에서 필드 추출
Question Generator | LLMChain + PromptTemplate | "다음 TIL 내용을 기반으로 면접 질문 1개 생성하라..."
Retriever | QdrantRetriever + SentenceTransformer | 유사 질문 검색을 위한 벡터 DB 질의
Answer Composer | LLMChain + PromptTemplate | "이 질문에 대해 TIL 내용을 참고하여 상위 난이도 기준으로 답변하라"

</div></div>
<hr data-start="1086" data-end="1089" class="">
<h2 data-start="1091" data-end="1107" class="">🧠 사용된 도구/리소스</h2>
<ul data-start="1108" data-end="1282">
<li data-start="1108" data-end="1138" class="">
<p data-start="1110" data-end="1138" class=""><strong data-start="1110" data-end="1123">LangChain</strong>: 체인 관리 및 흐름 구성</p>
</li>
<li data-start="1139" data-end="1168" class="">
<p data-start="1141" data-end="1168" class=""><strong data-start="1141" data-end="1151">Qdrant</strong>: 벡터 DB, 문맥 검색 용도</p>
</li>
<li data-start="1169" data-end="1216" class="">
<p data-start="1171" data-end="1216" class=""><strong data-start="1171" data-end="1190">HuggingFace LLM</strong> (<code data-start="1192" data-end="1204">phi-4-mini</code>) 또는 <code data-start="1209" data-end="1216">Gemma</code></p>
</li>
<li data-start="1217" data-end="1282" class="">
<p data-start="1219" data-end="1282" class=""><strong data-start="1219" data-end="1242">SentenceTransformer</strong> (<code data-start="1244" data-end="1273">jhgan/ko-sroberta-multitask</code>): 질문 벡터화</p>
</li>
</ul>
<hr data-start="1284" data-end="1287" class="">
<h2 data-start="1289" data-end="1309" class="">✅ 이 체인 구조를 채택한 이유</h2>
<ul data-start="1311" data-end="1436">
<li data-start="1311" data-end="1347" class="">
<p data-start="1313" data-end="1347" class="">단일 모델 호출 시 한계: 난이도 반영 부족, 정답 품질 낮음</p>
</li>
<li data-start="1348" data-end="1436" class="">
<p data-start="1350" data-end="1364" class="">체인 구조 도입 시 이점:</p>
<ul data-start="1367" data-end="1436">
<li data-start="1367" data-end="1385" class="">
<p data-start="1369" data-end="1385" class="">사용자 맞춤형 질문 품질 향상</p>
</li>
<li data-start="1388" data-end="1415" class="">
<p data-start="1390" data-end="1415" class="">기존 질문 활용 (RAG 구조), 정확도 증가</p>
</li>
<li data-start="1418" data-end="1436" class="">
<p data-start="1420" data-end="1436" class="">단계별 디버깅 및 테스트 용이</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1438" data-end="1441" class="">
<h2 data-start="1443" data-end="1462" class="">📝 요약: 체인 구조의 장점</h2>
<ul data-start="1464" data-end="1566">
<li data-start="1464" data-end="1508" class="">
<p data-start="1466" data-end="1508" class=""><strong data-start="1466" data-end="1487">다단계 추론 + 외부 검색 필요</strong> → LangChain 체인 방식 필수</p>
</li>
<li data-start="1509" data-end="1530" class="">
<p data-start="1511" data-end="1530" class="">유연한 흐름 제어로 답변 정확도 ↑</p>
</li>
<li data-start="1531" data-end="1566" class="">
<p data-start="1533" data-end="1566" class="">유지보수 및 기능 확장에 유리 (예: 키워드 추출 추가 등)</p></li></ul>