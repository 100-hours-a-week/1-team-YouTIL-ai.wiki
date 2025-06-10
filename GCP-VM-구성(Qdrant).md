# 1. GCP VM 생성(qdrant-server)

### GCP VM 기본정보

![Image](https://github.com/user-attachments/assets/a527dc78-0532-44be-99ea-b05bdb07fd20)

### GCP VM 구성

![image](https://github.com/user-attachments/assets/51b3ad18-bfc7-49cb-8c09-d3f87697854e)

### GCP VM 저장공간 및 OS

![image](https://github.com/user-attachments/assets/b3fd63c0-8657-4f5c-a40b-172da96822d5)

# 2. Ubuntu 도커 설치(22.04 LTS)

1. **Ubuntu 패키지 설치 업데이트**

```bash
sudo apt-get update
```

2. **필요한 패키지 설치**

```bash
sudo apt-get install -y ca-certificates curl gnupg lsb-release
```

3.  **Docker의 공식 GPG키를 추가**

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

```

4. Docker 레포지토리 등록

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

```

5. **시스템 패키지 업데이트**

```bash
sudo apt-get update
```

6.  **Docker 설치**

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

7. **Docker 설치 확인**
```bash
docker --version
```
<h1>3. Qdrant 설치 및 접근</h1>
<ol>
<li>Qdrant 이미지 설치</li>
</ol>
<pre><code class="language-bash">docker pull qdrant/qdrant
</code></pre>
<ol>
<li>Qdrant 컨테이너 실행(계속 Permission denied 문제 발생 하면 sudo 앞에 붙이기)</li>
</ol>
<ul>
<li>외부 IP로도 접근할 수 있게 하려면 6334번 포트도 열어야 함</li>
<li><code>—restart=always</code>: 인스턴스 재시작시 자동으로 컨테이너 실행</li>
</ul>
<pre><code class="language-docker">docker run -d --name qdrant-test-server \\
  -p 6333:6333 \\
  -p 6334:6334 \\
  --restart=always \\
  -v /home/mmm060400/qdrant/storage \\
  qdrant/qdrant
</code></pre>
<ol>
<li>외부 접근 허용을 위한 GCP 방화벽 추가
<ul>
<li>GCP 콘솔 접속</li>
<li>좌측 메뉴 → <strong>VPC 네트워크</strong> → <strong>방화벽 규칙</strong> 클릭</li>
<li>&quot;<strong>방화벽 규칙 만들기</strong>&quot; 버튼 클릭</li>
<li>아래처럼 설정(나머지 설정은 무시)</li>
</ul>
</li>
</ol>

항목 | 값
-- | --
이름 | allow-qdrant-ports
대상 | 모두 (all instances) 또는 특정 VM 네트워크 태그
트래픽 방향 | 수신 (Ingress)
IP 범위 | 0.0.0.0/0 (테스트용: 모든 IP 허용)
허용할 포트 | 6333,6334


<hr>
<h1>4. Qdrant Web UI 접속</h1>
<pre><code class="language-bash"># GCP 인스턴스 외부 IP 복붙하기
http://&lt;GCP 인스턴스 외부 IP&gt;:6334/dashboard
</code></pre>
<!-- notionvc: 5c566ace-9362-42f8-8a8f-aa68b1031e77 -->

![image](https://github.com/user-attachments/assets/42bee5e4-9a48-471e-bd02-520cee2c7452)
