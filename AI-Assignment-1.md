# 단계 1: 모델 API 설계

[1팀 api 명세 Template 구글 스프레드시트](https://docs.google.com/spreadsheets/d/1rRXZYbQd_aPK2ijTWzdA6RsStcZJAy0ZxAd9_azm_j0/edit?gid=1878554884#gid=1878554884)

<h3>📍Github Commit 데이터 기반 Til 생성 API</h3>
<ul>
<li>
<p>엔드포인트: <code>POST/user/til_generate</code></p>

스키마 항목 | Type
-- | --
email | String
date | String
repo | String
files | List
filepath | String
latest_code | String
patches | List
commit_message | String
patch | String


</li>
<!-- notionvc: 7981837a-4f2a-4eda-8cdd-01c365ab9dca -->

<li>
<p>JSON body</p>
<pre><code class="language-json">{
      "email": "a01088415234@gmail.com",
      "date": "2025-04-14"
      "repo": "Translator_Practice",
      "files": [
        {
          "filepath": "main.py",
          "latest_code": "import pandas as pd\nimport numpy as np\nimport torch\nimport torch.nn as nn\nimport torch.optim as optim\nfrom torch.optim....",
          "patches": [
            {
              "commit_message": "Add files via upload",
              "patch": "@@ -0,0 +1,135 @@\n+import pandas as pd\n+import numpy as np\n+import torch\n+import torch.nn as nn\n+import torch.optim as optim\n+from torch.optim.lr_scheduler import CosineAnnealingWarmRestarts\n+\n+from Transformer import *\n+from transformers import MarianMTModel, MarianTokenizer # MT:..."
            }
    						      ]
        },
        {
          "filepath": "Train.py",
          "latest_code": "import torch\nimport math\...",
          "patches": [
            {
              "commit_message": "Train, Test Update, Complete",
              "patch": "@@ -1,112 +1,121 @@\n import torch\n import math\n-# from transformers import Token\n import matplotlib.pyplot as plt\n from tqdm import tqdm\n \n+class NoamScheduler:\n+    def __init__(self, optimizer, d_model, warmup_steps, LR_scale = 1):\n+ ..."
            }
    						      ]
    		 }
    }
</code></pre>
</li>

<li>
<p>response 예시</p>
<pre><code class="language-json">{
  &quot;user&quot;: &quot;test1@gmail.com&quot;,
  &quot;repo&quot;: &quot;repo1&quot;,
  &quot;title&quot;: &quot;2025-04-14 TIL - Kakao 로그인 요청 방식 개선&quot;,
  &quot;keywords&quot;: [&quot;빌더 패턴&quot;, &quot;로그인 요청&quot;, &quot;테스트 코드&quot;],
  &quot;content&quot;: &quot;# 2025-04-14 TIL\\n\\n- KakaoLoginRequest 객체를 생성자 방식에서 빌더 패턴으로 변경하였습니다.\\n  ```java\\n  KakaoLoginRequest.builder()\\n      .kakaoId(\\&quot;kakao123\\&quot;)\\n      .deviceToken(\\&quot;deviceToken\\&quot;)\\n      .build();\\n  ```\\n- 빌더 패턴은 가독성을 높이고, 선택적 인자 사용이 가능하며, 유지보수에 유리합니다.\\n- 테스트 코드에서 초기화 방식이 명확해졌으며, 인자 순서 실수를 방지할 수 있습니다.&quot;
}
</code></pre>
</li>
</ul>

<h3>📍당일 Til 기반 모의 면접 질문지 생성 API (2차 MVP 서비스 출시)</h3>
<ul>
<li>
<p>엔드 포인트: <code>POST/user/interview_generate</code></p>

스키마 항목 | TYPE | 설명
-- | -- | --
email | String | 사용자의 github 주소
date | String | 요청 날짜
difficulty | String | 난이도 (상, 중, 하) 택1
til | String | 학습 내용 (Today I Learned)
</li>

<li>
<p>JSON body</p>
<pre><code class="language-json">{
    &quot;email&quot;: &quot;test@gmail.com&quot;,
    &quot;date&quot;: &quot;2025-04-11&quot;,
    &quot;difficulty&quot;: &quot;중&quot;
    &quot;til&quot;: &quot;오늘은 FastAPI에서 POST 요청 처리 방식을 학습했고, Pydantic으로 요청 데이터를 검증하는 로직을 적용했다.&quot;,
}
</code></pre>
</li>
<!-- notionvc: af6de84d-f81d-462f-87f6-a4c4fd74c652 -->

<li>
<p>response 예시</p>
<pre><code class="language-json">{
  &quot;summary&quot;: &quot;FastAPI 유효성 검사 질문&quot;,
  &quot;question&quot;: &quot;FastAPI에서 POST 요청을 처리할 때, Pydantic을 통한 유효성 검사의 흐름을 설명해주세요.&quot;,
  &quot;answer&quot;: &quot;FastAPI에서는 Pydantic을 사용하여 요청 바디를 검증할 수 있으며, 모델 기반으로 스키마를 정의한 뒤...&quot;
}
</code></pre>
</li>

<li>
<p>오류 응답 예시</p>
400 <code>Bad Requests</code>
<pre><code class="language-json">
[
  {
    "message": "필수 입력값이 비어 있거나 공백만 포함되어 있습니다.",
    "error_code": "EMPTY_INPUT_ERROR",
    "data": null
  },
  {
    "message": "입력된 내용이 AI 질문 생성에 적합하지 않습니다. 의미 있는 문장을 입력해주세요.",
    "error_code": "MEANINGLESS_INPUT_ERROR",
    "data": null
  },
  {
    "message": "입력된 TIL에서 기술적인 내용을 찾을 수 없어 질문을 생성할 수 없습니다.",
    "error_code": "NO_TECH_CONTENT_ERROR",
    "data": null
  },
]
</code></pre>

500 <code>Internal Server Error</code>
<pre><code class="language-json">
[
  {
    "message": "AI 모델 응답 생성 중 오류가 발생했습니다.",
    "error_code": "MODEL_GENERATION_ERROR",
    "data": null
  },
  {
    "message": "임베딩 처리 중 내부 오류가 발생했습니다.",
    "error_code": "EMBEDDING_ERROR",
    "data": null
  },
  {
    "message": "AI 모델 서버와의 연결에 실패했습니다.",
    "error_code": "MODEL_CONNECTION_ERROR",
    "data": null
  },
  {
    "message": "예상치 못한 서버 오류가 발생했습니다. 관리자에게 문의해주세요.",
    "error_code": "UNKNOWN_SERVER_ERROR",
    "data": null
  }
]
</code></pre>
</li>
</ul>
<!-- notionvc: 8651adc3-9ebd-4ce4-af4d-821cea447354 -->