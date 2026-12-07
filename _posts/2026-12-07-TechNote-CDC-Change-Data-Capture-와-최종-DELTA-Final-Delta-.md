---
layout: post
title: "TechNote(CDC(Change Data Capture)와 최종 DELTA(Final Delta))"
date: 2026-12-07
categories: technote
tags: [technote]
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
<script defer src="[https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js](https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js)"></script>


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

## [데이터베이스(DB)] CDC(Change Data Capture)와 최종 DELTA(Final Delta)

<b>[상세 내용]</b>

<b>CDC(Change Data Capture)와 최종 DELTA(Final Delta)</b>는 주로 데이터베이스 및 ETL/데이터 파이프라인 환경에서 변경된 데이터를 추출하고 동기화하는 방식을 설명할 때 사용되는 개념입니다.

두 방식의 핵심 차이는 <b>"변경 이력을 모두 추적할 것인가(CDC)"</b>, 아니면 <b>"특정 시점의 최종 결과만 반영할 것인가(최종 DELTA)"</b>에 있습니다.

1\. CDC (Change Data Capture)

데이터베이스에서 발생하는 <b>모든 변경 사항(Insert, Update, Delete)을 실시간 또는 준실시간으로 포착</b>하여 대상 시스템에 전달하는 기술입니다.

- <b>작동 방식:</b> 주로 DB의 트랜잭션 로그(Redo Log, Binlog 등)를 읽어 변경 이벤트를 순차적으로 캡처합니다.  
- <b>특징:</b>  
- 데이터가 A → B → C로 바뀌었다면, B로 바뀐 이력과 C로 바뀐 이력이 <b>모두 기록</b>됩니다.  
- 데이터 삭제(Delete) 이력도 정확히 파악할 수 있습니다.  
- <b>장점:</b> 실시간성이 뛰어나며, 원본 DB에 부하를 거의 주지 않고 모든 변경 히스토리를 보존할 수 있습니다.  
- <b>단점:</b> 구축 및 운영 복잡도가 높고, 로그 보관 주기 관리 등 인프라 설정이 까다로울 수 있습니다.

2\. 최종 DELTA (Final Delta / Net Change)

일정 주기(배치)마다 원본 데이터와 대상 데이터를 비교하거나 특정 기준(수정일시 등)을 통해 <b>최종적으로 변경된 상태(Net Change)만 추출</b>하여 반영하는 방식입니다.

- <b>작동 방식:</b> 주로 테이블의 `updated_at`(최종 수정일) 컬럼을 조회하거나, 전체 스냅샷을 비교(Diff)하여 변경분을 찾아냅니다.  
- <b>특징:</b>  
- 배치 주기 사이에 데이터가 A → B → C로 바뀌었다면, 중간 과정(B)은 생략되고 <b>최종 상태인 C만 반영</b>됩니다.  
- 물리적 삭제(Hard Delete)된 데이터는 별도의 삭제 플래그(`is_deleted`)가 없으면 파악하기 어렵습니다.  
- <b>장점:</b> 구현이 직관적이고 간단하며, 중간 변경 과정을 무시하므로 처리해야 할 데이터 양이 줄어듭니다.  
- <b>단점:</b> 실시간성이 떨어지며, 원본 DB에 직접 쿼리를 날려 조회할 경우 부하가 발생할 수 있습니다.

한눈에 보는 비교

| 구분 | CDC (Change Data Capture) | 최종 DELTA (Net Change) |
|---|---|---|
| 추출 대상 | 모든 변경 이력 (A → B → C 모두 기록) | 최종 결과 상태 (A → C만 기록) |
| 처리 주기 | 실시간 / 준실시간 (스트리밍) | 주기적 배치 (1시간, 1일 등) |
| 삭제(Delete) 감지 | 로그를 통해 즉시 감지 가능 | 별도 로직(Soft Delete 등) 없으면 어려움 |
| 구현 난이도 | 높음 (Debezium, Kafka 등 전용 툴 필요) | 낮음 (SQL 쿼리, 배치 스크립트 등으로 가능) |
| 주요 활용처 | 실시간 분석, 마이크로서비스 간 데이터 동기화, 감사(Audit) 로그 | 일 단위 데이터 웨어하우스(DW) 적재, 정기 리포팅 |

어떤 것을 선택해야 할까요?

- <b>CDC가 적합한 경우:</b> 금융 거래, 실시간 재고 관리, 데이터 변경 이력(Audit)이 모두 남아야 하는 경우, 혹은 원본 DB의 부하를 최소화하면서 실시간으로 데이터를 동기화해야 할 때 추천합니다.  
- <b>최종 DELTA가 적합한 경우:</b> 하루 한 번 정산이나 리포트용 데이터를 만들 때, 중간 변경 과정은 중요하지 않고 현재 최신 상태만 맞추면 될 때 가장 효율적입니다.

혹시 현재 <b>구축하려는 시스템의 환경</b>(사용 중인 DB 종류, 툴 등)이나 <b>데이터 동기화 주기</b>를 알려주시면, 상황에 더 알맞은 아키텍처나 구현 방법을 추천해 드릴 수 있습니다.

