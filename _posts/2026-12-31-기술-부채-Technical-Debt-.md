---
layout: post
title: "기술 부채(Technical Debt)"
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

## Ⅰ. 기술 부채(Technical Debt)의 개요

### 1. 개념

단기적인 빠른 출시(Time-to-Market)나 개발 편의성을 위해 최적의 설계·구현 대신 차선책을 선택함으로써, 향후 시스템의 유지보수성과 확장성을 저하시키고 추가 비용을 유발하는 잠재적 리스크이다. 최근에는 생성형 AI 코딩 도구의 무분별한 코드 생성·복붙이 겹치며 정량적 통제의 중요성이 더욱 커지고 있다.

### 2. 기술 부채의 비용 구조 (원금과 이자)

- <b>원금 (Principal):</b> 잘못된 설계나 코드 스멜(Code Smell)을 올바른 구조로 <b>리팩토링·재설계하는 데 소요되는 비용</b>  
- <b>이자 (Interest):</b> 부채를 상환하지 않고 방치할 때, 신규 기능 추가·버그 수정·온보딩마다 반복적으로 발생하는 <b>유지보수 지연 및 장애 비용</b> (방치 시 복리 형태로 급증)

## Ⅱ. 마틴 파울러(Martin Fowler)의 기술 부채 4사분면

기술 부채를 의도성(의도적/비의도적)과 신중성(신중함/무모함)의 2개 축으로 분류하여 원인별 대응 전략을 수립한다.

| <b>구분</b> | <b>의도적 (Deliberate)</b> | <b>비의도적 (Inadvertent)</b> |
|---|---|---|
| <b>신중함 (Prudent)</b> | <b>"지금 출시하고 결과에 대처하자"</b>      • 비즈니스 기회를 위한 전략적 의사결정      • *대응:* 출시 직후 명확한 상환 일정 수립 | <b>"다 만들고 나니 어떻게 설계했어야 했는지 알겠다"</b>      • 개발 과정 중 도메인 이해도 상승으로 자연 발생      • *대응:* 점진적 리팩토링 및 아키텍처 개선 |
| <b>무모함 (Reckless)</b> | <b>"설계할 시간이 없다"</b>      • 무리한 일정 압박으로 기본 품질·테스트 생략      • *대응:* 경영진·PM 인식 개선 및 품질 게이트 강제 | <b>"레이어링(계층화)이 무엇인가?"</b>      • 개발 역량·코딩 표준·아키텍처 가이드 부재      • *대응:* 시니어 코드 리뷰, 페어 프로그래밍, 교육 |

## Ⅲ. 정량적 관리 기법: SQALE 모델

SQALE (Software Quality Assessment based on Lifecycle Expectations)은 소스코드의 품질 결함을 ISO/IEC 25010 품질 특성(유지보수성, 신뢰성 등)과 연계하여 <b>수정 소요 시간 및 비용으로 정량화</b>하는 평가 방법론으로, SonarQube 등 정적 분석 도구의 핵심 엔진으로 활용된다.

### 1. 핵심 정량 지표: 기술 부채 비율(TDR)

- <b>수정 비용 (Remediation Cost):</b> 탐지된 모든 코드 스멜·취약점·결함을 수정하는 데 필요한 총 소요 시간 (부채 원금)  
- <b>개발 비용 (Development Cost):</b> 현재 시스템 전체를 처음부터 새로 개발하는 데 드는 추정 시간 (LOC × 라인당 개발 시간)  
- <b>기술 부채 비율 (TDR: Technical Debt Ratio):</b>  
TDR(%)=수정비용(RemediationCost)개발비용(DevelopmentCost)×100TDR (\%) = \frac{수정 비용 (Remediation Cost)}{개발 비용 (Development Cost)} × 100TDR(%)=개발비용(DevelopmentCost)수정비용(RemediationCost)×100

### 2. SQALE 유지보수성 등급 (Rating) 체계

| <b>등급</b> | <b>A (최우수)</b> | <b>B (양호)</b> | <b>C (보통)</b> | <b>D (위험)</b> | <b>E (심각)</b> |
|---|---|---|---|---|---|
| <b>TDR 기준</b> | 5% 이하 | 6% ~ 10% | 11% ~ 20% | 21% ~ 50% | 50% 초과 |

## Ⅳ. 기술 부채의 실무 통제 및 상환 전략

1\. <b>CI/CD 품질 게이트(Quality Gate) 자동화:</b> 정적 분석 도구(SonarQube 등)를 CI/CD 파이프라인에 통합하여, 신규·수정 코드의 TDR, 중복 코드 비율, 테스트 커버리지 기준 미달 시 빌드·머지를 자동 차단(<b>Clean as You Code</b> 원칙 적용)한다.

2\. <b>지속적 리팩토링 및 백로그 정례화:</b> 기술 부채를 정식 이슈(백로그)로 등록·가시화하고, 매 스프린트 개발 용량의 <b>15~20%를 리팩토링 및 테스트 자동화에 고정 할당</b>하여 부채가 임계치를 넘지 않도록 상시 상환한다.

