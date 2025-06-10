<html><head></head><body><h1>YouTIL AI Wiki 🤖</h1>
<h3><a href="">서비스 바로가기</a></h3>
<p><a href="https://github.com/100-hours-a-week/1-team-YouTIL-wiki/wiki">Team Wiki</a></p>

## 📌 목차
> - [사용 기술](#사용-기술)
> - [설계 문서](#설계-문서)
>   - [모델 API 설계](./단계-1:-모델-API-설계)
>   - [모델 추론 성능 최적화](./단계-2:-모델-추론-성능-최적화)
>   - [서비스 아키텍처 모듈화](./단계-3:-서비스-아키텍처-모듈화)
>   - [LangChain 기반 멀티스텝 AI 구현 검토](./단계-4:-LangChain-기반-멀티스텝-AI-구현-검토)
>   - [RAG (Retrieval Augmented Generation) 적용 설계](./단계-5:-RAG-(Retrieval-Augmented-Generation)-적용-설계)
>   - [MCP (모델 컨텍스트 프로토콜) 활용 설계](./단계-6:-MCP-(모델-컨텍스트-프로토콜)-활용-설계)
>   - [서비스 인프라 확장성과 모니터링 설계](./단계-7:-서비스-인프라-확장성과-모니터링-설계)
>   - [최종 통합 설계 및 회고](./단계-8:-최종-통합-설계-및-회고)
> - [MVP 개발](#개발-MVP)
>   - [Monitoring Infra 구축](./MVP-Monitoring:Prometheus-Grafana-dashboard-연동)
>   - [VectorDB 구축(Qdrant)](./GCP-VM-구성(Qdrant))
>   - [LLM as a Judge 평가 결과 MySQL DB 구축](./til-MySQL-Auto-Pipeline)

## 사용 기술
구분 | 도구 | 비고
---|---|-----
base model | Gemma3, Mistral | 
vector DB | Qdrant | 
stack | PyTorch | 
serving | vLLM, Fast API |
dev environment | GCP, Nvidia | Docker