## Prometheus란?

metric 수집, 시각화, 알림 등을 제공하는 오픈소스 모니터링 시스템

## Prometheus 설치 전 GCP 방화벽 설정

- **VPC 네트워크 > 방화벽 규칙**으로 이동
- `방화벽 규칙 만들기`
- 아래와 같이 입력:
    - **이름**: `allow-prometheus-9090` (또는 원하는 이름)
    - **대상**: `모든 인스턴스`
    - **소스 IP 범위**: `0.0.0.0/0` (or 내 IP만: `XXX.XXX.XXX.XXX/32`)
    - **포트**: `9090` (또는 `3000,8000,9090,9100` 같이 쉼표로 여러 개)

## Prometheus.yaml

수정 권한 명령어: `sudo chmod o+w /etc/prometheus/prometheus.yml`

수정 후 yaml 문법 확인: `promtool check config /etc/prometheus/prometheus.yml`

```yaml
# Sample config for Prometheus.

global:
  scrape_interval:     1s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 1s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
      monitor: 'example'

# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets: ['localhost:9093']

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 1s
    scrape_timeout: 1s

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.
    static_configs:
      - targets: ['localhost:9090']

  - job_name: "node"
    # If prometheus-node-exporter is installed, grab stats about the local
    # machine by default.
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'dcgm'
    static_configs:
      - targets: ['localhost:9400']

  - job_name: 'fastapi'
    scrape_interval: 2s
    static_configs:
      - targets: ['localhost:8000'] 

```

## 1. Prometheus 설치(9100번 포트)

```bash
sudo apt-get update
sudo apt-get install -y prometheus prometheus-node-exporter prometheus-pushgateway prometheus-alertmanager
```

Prometheus 버전 확인

- `prometheus —version`

---

## **2. Grafana 설치(3000번 포트)**

```bash
# 1. GPG 키 추가
sudo apt-get install -y gnupg2 curl
curl -fsSL https://apt.grafana.com/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/grafana.gpg

# 2. APT 저장소 추가
echo "deb [signed-by=/usr/share/keyrings/grafana.gpg] https://apt.grafana.com stable main" | \
  sudo tee /etc/apt/sources.list.d/grafana.list

# 3. 설치
sudo apt-get update
sudo apt-get install grafana

# 4. grafana 서버 시작
sudo systemctl start grafana-server
sudo systemctl status grafana-server

# 인스턴스 시작마다 그라파나 자동 실행
systemctl enable grafana-server
```

### Grafana 로그인(url: <GCP 외부 IP>/3000)

- 초기 로그인 정보
    - username: admin
    - password: admin(변경가능)

![Image](https://github.com/user-attachments/assets/902c2c01-789b-4c42-bf16-ff40966858ec)

<h2>3. node_exporter 설치(GCP 모니터링으로 대체 가능)</h2>
<p><code>node_exporter</code>는 서버의 리소스를 수집하여 <code>metric</code>을 제공</p>
<pre><code class="language-bash">sudo apt-get update
sudo apt-get install prometheus-node-exporter
</code></pre>
<p><code>node_exporter</code>를 <code>systemctl</code>명령어로 실행하기 위해 아래의 명령어를 통해 파일을 작성</p>
<pre><code class="language-bash">sudo vi /etc/systemd/system/prometheus-node-exporter.service

---
# 이어서 아래 내용 복붙
 [Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus-node-exporter

[Install]
WantedBy=multi-user.target
</code></pre>
<p><code>node_exporter</code>실행 및 재기동 시 자동으로 <code>node_exporter</code>가 실행이 되도록 설정</p>
<pre><code class="language-bash">sudo systemctl daemon-reload
sudo systemctl start prometheus-node-exporter # node_exporter 실행
sudo systemctl enable prometheus-node-exporter # 재기동시 node_exporter 자동으로 실행되도록 설정
</code></pre>
<hr>
<h2>4. GPU 모니터링 연동</h2>
<h3>1. DCGM Exporter 다운로드 및 실행</h3>
<ul>
<li>도커 설치</li>
<li>DCGM 이미지 도커 run</li>
</ul>
<pre><code class="language-bash"># docker run # 모든 GPU 모니터링
docker run -d \\
  --name dcgm-exporter \\
  --restart=always \\
  --gpus all \\
  --cap-add=SYS_ADMIN \\
  -p 9400:9400 \\
  nvcr.io/nvidia/k8s/dcgm-exporter:4.2.3-4.1.1-ubuntu22.04

</code></pre>

옵션 | 설명
-- | --
-d | 백그라운드 실행
--name | 컨테이너 이름 지정
--restart=always | 인스턴스 재부팅 시 자동 시작
--gpus all | GPU 접근 권한 부여
--cap-add=SYS_ADMIN | dcgm-exporter가 시스템 메트릭을 수집하는 데 필요
-p 9400:9400 | 호스트 → 컨테이너 포트 포워딩
마지막 줄 | 실행할 Docker 이미지


<h3>2. Prometheus.yaml DCGM 추가</h3>
<pre><code class="language-bash">scrape_configs:
  - job_name: 'dcgm'
    static_configs:
      - targets: ['localhost:9400']
</code></pre>
<h3>3. Prometheus 재시작</h3>
<pre><code class="language-bash">sudo systemctl restart prometheus
</code></pre>
<h3>4. Dashboard 연동</h3>
<ul>
<li>Dashboard → Import(16110)</li>
<li>instance: localhost:9400</li>
<li>gpu: all</li>
</ul>
<!-- notionvc: 6e0ba000-64e7-457f-b799-996ea58cf1de -->

![Image](https://github.com/user-attachments/assets/a9e66398-4917-47f4-9fbd-39835a7e734b)

## 5. FastAPI 로그 수집

### 1. [[main.py](http://main.py/)](http://main.py) 프로메테우스 패키지 import

FastAPI 연동 코드에 `prometheus_fastapi_instrumentator` 로 endpoint 삽입

```python
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI(debug=True)
# 프로메테우스 연동
Instrumentator().instrument(app).expose(app, endpoint="/metrics")
```

### 2. Prometheus.yaml fastAPI 반영

```python
  - job_name: 'fastapi'
    scrape_interval: 2s
    static_configs:
      - targets: ['localhost:8000'] 
```

### 3. Grafana Dashboard import

- Dashboard → Import(22676)
- Application name: fastapi

![Image](https://github.com/user-attachments/assets/eaadd49b-e30a-4128-b29d-a43d94f121ea)

## 6. vLLM Grafana 연동

### 1. Grafana Dashboard JSON 파일 Import

### 2. Grafana dashboard 에러 해결

- `rate(vllm:prompt_tokens_total{model_name="$model_name"}[$__rate_interval])`
    - `$__rate_interval` → `1m`
- __rate_interval(1m0) → 1m 수정 후 대시보드 정상 작동 확인

![Image](https://github.com/user-attachments/assets/7f6204ef-9516-4b0b-8381-0b28ff8da356)

참고 링크: 
- [Prometheus + Grafana 적용기](https://velog.io/@betalabs/Prometheus-Grafana-%EC%A0%81%EC%9A%A9%EA%B8%B0)
- [grafana.json](https://docs.vllm.ai/en/latest/getting_started/examples/prometheus_grafana.html)