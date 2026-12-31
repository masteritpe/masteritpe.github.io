---
layout: post
title: "대규모 LLM 추론(Inference) 서빙"
date: 2026-12-31
categories: 예상문제
tags: [예상문제]
---


<script>
    window.MathJax = {
        tex: {
            inlineMath: [['$', '$'], ['\\(', '\\)']],
            displayMath: [['$$', '$$'], ['\\[', '\\]']],
            processEscapes: true
        }
    };
</script>
<script id="MathJax-script" defer src="[https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js](https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js)"></script>


<style>
.easy-box { background: linear-gradient(135deg, #fff8e1 0%, #fef5e7 100%); border-left: 4px solid #d68910; border-radius: 8px; padding: 16px 20px; margin-bottom: 28px; }
.easy-box .easy-title { font-size: 16px; font-weight: 700; color: #b9770e; margin-bottom: 10px; letter-spacing: 0.5px; }
.easy-box p { font-size: 15px; line-height: 1.7; color: #3a3a3a; word-break: keep-all; margin: 0; }

.visual-container { background: #fff; padding: 24px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.05); border: 1px solid #e2e8f0; margin-bottom: 32px; }
.visual-header { display: flex; align-items: center; gap: 8px; font-size: 18px; font-weight: 800; color: #1a3a6c; margin-bottom: 20px; padding-bottom: 14px; border-bottom: 2px solid #e8edf5; }

.table-presentation { width: 100%; border-radius: 8px; overflow: hidden; border: 1px solid #1a3a6c; }
.tp-header { display: flex; background: #1a3a6c; color: white; font-weight: 700; text-align: center; font-size: 15px; }
.tp-header-col { flex: 1; padding: 14px 10px; border-right: 1px solid rgba(255,255,255,0.2); word-break: keep-all; display: flex; align-items: center; justify-content: center; }
.tp-header-col:last-child { border-right: none; }
.tp-row { display: flex; border-bottom: 1px solid #e2e8f0; background: white; }
.tp-row:last-child { border-bottom: none; }
.tp-row:nth-child(even) { background: #f8fafc; }
.tp-col { flex: 1; padding: 14px 10px; font-size: 14.5px; text-align: center; border-right: 1px solid #e2e8f0; word-break: keep-all; color: #2d3748; display: flex; align-items: center; justify-content: center; }
.tp-col:last-child { border-right: none; }

.quote-card { background: linear-gradient(135deg, #f7f4ec 0%, #faf8f1 100%); border-radius: 12px; padding: 26px 28px; border-left: 5px solid #c0392b; box-shadow: 0 4px 12px rgba(0,0,0,0.06); margin-bottom: 32px; }
.quote-card .quote-header { font-size: 14px; font-weight: 700; color: #c0392b; letter-spacing: 2px; margin-bottom: 14px; }
.quote-card .quote-ko { font-size: 18px; line-height: 1.6; color: #1a1a1a; font-weight: 600; word-break: keep-all; margin: 0; }

.split-2 { display: flex; align-items: stretch; gap: 12px; margin-bottom: 20px; }
.split-2-card { flex: 1; padding: 24px 20px; border-radius: 12px; background: #f8fafc; border: 1px solid #e2e8f0; text-align: center; font-size: 15px; font-weight: 700; color: #2d3748; line-height: 1.7; word-break: keep-all; }
.split-2-connector { font-size: 28px; font-weight: 900; color: #4a5568; display: flex; align-items: center; justify-content: center; }

.split-3 { display: flex; gap: 10px; margin-bottom: 20px;}
.split-3-item { flex: 1; padding: 16px 10px; border-radius: 12px; text-align: center; background: #f8fafc; border: 1px solid #e2e8f0; }
.split-3-item.c1 { background: #fff5f5; border-top: 4px solid #fc8181; }
.split-3-item.c2 { background: #fffaf0; border-top: 4px solid #fbd38d; }
.split-3-item.c3 { background: #f0fff4; border-top: 4px solid #9ae6b4; }
.split-label { font-size: 12px; color: #718096; margin-bottom: 6px; font-weight: 700; }
.split-val { font-size: 15px; font-weight: 800; color: #2d3748; line-height: 1.4; }

.dueum-box { background-color: #1a3a6c; color: #ffffff; border-radius: 8px; padding: 16px 20px; margin-top: 8px; margin-bottom: 24px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
#previewText .dueum-box p, .dueum-box p { font-size: 16.5px !important; line-height: 1.7 !important; color: #ffffff !important; word-break: keep-all !important; margin: 0 !important; font-weight: 700 !important; }
</style>

## 상세 내용

## Ⅰ. 대규모 LLM 추론(Inference) 서빙의 개요

### 1. AI 패러다임의 전환: 학습(Training)에서 추론(Inference)으로

기업의 AI 전략이 대규모 파운데이션 모델의 사전 학습 단계를 지나, 수만 명의 동시 사용자에게 실시간으로 응답을 제공하는 <b>추론(Inference) 서비스</b> 단계로 전환되었다. 수백억~수천억 파라미터 규모의 LLM을 안정적으로 운영하기 위해서는 고가의 GPU 자원 효율을 극대화하는 동시에, 사용자 체감 지연 시간을 최소화하는 <b>고성능 분산 서빙 아키텍처</b>가 필수적이다.

### 2. LLM 추론 서비스의 핵심 SLA 성능 지표

- <b>TTFT (Time To First Token, 첫 토큰 생성 시간):</b> 사용자 프롬프트 입력 후 첫 번째 응답 토큰이 출력되기까지 걸리는 시간 (체감 반응성 결정)  
- <b>TPOT (Time Per Output Token, 토큰 간 지연 시간):</b> 첫 토큰 이후 다음 토큰 하나를 생성하는 데 소요되는 평균 시간 (스트리밍 읽기 속도 결정)  
- <b>Throughput (처리량, Tokens/sec):</b> 단위 시간당 시스템 전체가 생성하는 총 토큰 수 (인프라 비용 효율성·TCO 결정)

## Ⅱ. LLM 추론 2단계(Prefill vs Decode)의 하드웨어 병목 특성 비교

Transformer 기반 자기회귀(Autoregressive) LLM의 추론은 구조적으로 상반된 하드웨어 특성을 가진 <b>Prefill</b>과 <b>Decode</b> 2단계로 나뉜다.

### 1. Prefill 단계 vs Decode 단계 비교

| <b>구분</b> | <b>Prefill (프리필) 단계</b> | <b>Decode (디코드) 단계</b> |
|---|---|---|
| <b>동작 원리</b> | 입력 프롬프트 전체 토큰을 <b>한 번에 병렬 처리</b>하여 초기 KV Cache 생성 및 첫 토큰 출력 | 이전 토큰과 누적된 KV Cache를 참조해 <b>토큰을 1개씩 순차(Autoregressive) 생성</b> |
| <b>하드웨어 병목</b> | <b>연산 집약적 (Compute-Bound)</b> — 대규모 행렬 곱셈(GEMM)으로 GPU 연산기(Tensor Core) 포화 | <b>메모리 대역폭 집약적 (Memory-Bandwidth-Bound)</b> — 토큰 1개 생성마다 전체 모델 가중치와 KV Cache를 HBM에서 로드 |
| <b>핵심 영향 지표</b> | <b>TTFT (첫 토큰 지연 시간)</b> | <b>TPOT (토큰 간 지연 시간) 및 전체 처리량</b> |
| <b>배치(Batch) 효과</b> | 긴 프롬프트 1건만으로도 연산 포화 (배치 효과 제한적) | 배치 크기를 늘릴수록 가중치 로드 비용을 분산해 <b>처리량 급증</b> |

### 2. 혼합 서빙(Colocated Serving)의 간섭 문제

단일 GPU 인스턴스에서 Prefill과 Decode를 동시에 처리할 경우, 긴 프롬프트의 Prefill 연산이 GPU 연산 자원을 독점하여 진행 중이던 타 사용자의 Decode 토큰 생성이 멈추는 지연 스파이크(Interference)가 발생한다.

## Ⅲ. 처리량 극대화 및 지연 시간 단축을 위한 핵심 최적화 전략

### 1. Continuous Batching (동적 배칭 / Iteration-Level Batching)

- <b>기존 Static Batching의 한계:</b> 배치 내 가장 긴 응답이 끝날 때까지 먼저 완료된 요청의 GPU 슬롯이 유휴(Idle) 상태로 낭비된다.  
- <b>동작 원리:</b> 요청 단위가 아닌 <b>토큰 생성 반복(Iteration) 단위</b>로 배치를 동적 재구성하여, 응답이 완료된 요청은 즉시 반환하고 대기 큐의 신규 요청을 빈 슬롯에 즉각 투입한다. (처리량 2~10배 향상)

### 2. PagedAttention 기반 KV Cache 메모리 최적화

- <b>문제:</b> Decode 단계에서 생성되는 KV Cache는 출력 길이를 사전에 알 수 없어 연속 메모리 사전 할당 시 심각한 내부·외부 메모리 단편화(Fragmentation)를 유발해 배치 크기를 제한한다.  
- <b>해결 (vLLM):</b> OS의 가상 메모리 페이징 기법을 차용하여 KV Cache를 고정 크기 블록(Page)으로 분할·비연속 저장함으로써 메모리 낭비를 4% 미만으로 줄이고, 동일 프롬프트(시스템 프롬프트 등)의 Prefix Caching(KV Cache 공유)을 구현한다.

### 3. Speculative Decoding (추측 디코딩)

- <b>원리:</b> Decode의 메모리 대역폭 병목을 극복하기 위해, 속도가 매우 빠른 경량 드래프트 모델(Draft Model)이 먼저 KKK개의 후보 토큰을 연속 추측(Drafting)하면, 대형 타깃 모델(Target Model)이 이를 단 1회의 병렬 Forward Pass로 일괄 검증(Verification)한다.  
- <b>효과:</b> 타깃 모델의 출력 품질(확률 분포)을 100% 동일하게 유지(Lossless)하면서도 Decode 지연 시간(TPOT)을 <b>2~3배 단축</b>한다.

### 4. Prefill-Decode 분리 아키텍처 (Disaggregated Serving)

- <b>원리:</b> 연산 집약적인 <b>Prefill 전용 노드 풀</b>과 메모리 대역폭 집약적인 <b>Decode 전용 노드 풀</b>을 물리적으로 분리한다.  
- <b>동작:</b> Prefill 노드가 프롬프트를 처리해 생성한 KV Cache를 고속 인터커넥트(NVLink, RDMA/InfiniBand)를 통해 Decode 노드로 전송한다. 이를 통해 Prefill과 Decode 간 간섭을 원천 제거하고, 각 단계의 SLA(TTFT vs TPOT)에 맞춰 독립적인 오토스케일링과 이기종 GPU 배치가 가능하다.

## Ⅳ. 단일 GPU 한계 극복을 위한 분산 병렬화 서빙 아키텍처

70B~405B 이상의 초거대 모델은 단일 GPU VRAM(예: H100 80GB)에 적재할 수 없으므로 분산 병렬화 기법을 조합해 서빙한다.

### 1. 텐서 병렬화(TP) vs 파이프라인 병렬화(PP) 비교

| <b>구분</b> | <b>텐서 병렬화 (TP: Tensor Parallelism)</b> | <b>파이프라인 병렬화 (PP: Pipeline Parallelism)</b> |
|---|---|---|
| <b>분할 방식</b> | 모델의 <b>단일 레이어(행렬 가중치)를 수평 분할</b>하여 여러 GPU가 동시 연산 | 모델의 <b>전체 레이어들을 순차적 스테이지(Stage)로 수직 분할</b>하여 GPU에 배치 |
| <b>통신 빈도 및 대역폭</b> | 매 레이어마다 <b>All-Reduce</b> 집합 통신 발생 → <b>초고속 대역폭(NVLink) 필수</b> | 스테이지 경계에서만 Activation 텐서 P2P 전송 → <b>통신량 적음 (네트워크 부담 낮음)</b> |
| <b>지연 시간(Latency)</b> | 단일 요청의 연산을 병렬화하여 <b>TTFT·TPOT 단축에 매우 유리</b> | 순차적 스테이지 통과 및 파이프라인 버블(Bubble)로 <b>단일 요청 지연 증가</b> |
| <b>적합한 배치 범위</b> | <b>단일 노드 내(Intra-Node)</b> 다중 GPU (예: 8×GPU NVLink 연결) | <b>다중 노드 간(Inter-Node)</b> 초거대 모델 확장 및 처리량 극대화 |

### 2. 실무 하이브리드 분산 서빙 구성

실제 대규모 클러스터에서는 노드 내부는 TP(예: TP=8)로 묶어 지연 시간을 최소화하고, <b>노드 간에는 모델 복제본을 늘리는 데이터 병렬화(DP) 또는 초거대 모델의 경우 PP</b>를 결합한다. 또한 MoE(Mixture-of-Experts) 모델의 경우 전문가 레이어를 분산 배치하는 전문가 병렬화(EP: Expert Parallelism)를 추가 적용한다.

## Ⅴ. 실무 적용 시 고려사항 및 기술사적 제언

1\. <b>양자화(Quantization)와 하드웨어 가속의 병행:</b> 서빙 아키텍처 최적화와 함께 <b>FP8, INT4(AWQ, GPTQ)</b> 등 사후 양자화(PTQ)를 적용하여 모델 가중치와 KV Cache의 메모리 점유율을 50~75% 절감해야 한다. 특히 TensorRT-LLM, vLLM 등 최신 서빙 엔진의 커널 퓨전(FlashAttention-2/3)을 활용해 GPU 활용률을 극대화해야 한다.

2\. <b>토큰 기반 지능형 라우팅 및 FinOps 거버넌스:</b> 기존 HTTP 요청 수 기반 로드밸런싱은 프롬프트 길이 편차로 인해 심각한 GPU 부하 불균형을 초래한다. <b>KV Cache 적중률(Prefix-Aware Routing)과 실시간 대기 토큰 수를 반영한 LLM 전용 게이트웨이 라우팅</b>을 구축하고, SLA(TTFT/TPOT) 달성률 대비 100만 토큰당 추론 비용($/1M Tokens)을 FinOps 핵심 지표로 관리해야 한다.

