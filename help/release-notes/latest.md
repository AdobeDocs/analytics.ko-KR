---
title: 현재 Adobe Analytics 릴리스 정보
description: 현재 Adobe Analytics 릴리스 정보 보기
feature: Release Notes
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 63fd2c99dcb3dd4abc07c1a49ce7cae813c5d929
workflow-type: tm+mt
source-wordcount: '2173'
ht-degree: 23%
---
# 최신 Adobe Analytics 릴리스 정보 (2026년 10월~12월)

**마지막 업데이트**: 2026년 12월 16일

이 릴리스 정보는 2026년 10월 릴리스 기간을 다룹니다. Adobe Analytics 릴리스는 기능 배포에 대한 보다 확장 가능한 단계별 접근 방식을 고려하는 [연속 게재 모델](releases.md)에서 작동합니다. 따라서 이들 릴리스 정보는 월별로 여러 차례 업데이트됩니다. 이들 릴리스 정보를 정기적으로 확인하십시오.

## 새로운 기능 또는 개선 사항 {#features}

| 기능 및 설명 | [롤아웃 시작](releases.md) | [일반 가용성](releases.md) |
| ----------- | ---------- | ---- |
| **Adobe Analytics MCP 서버에 대한 읽기 전용 권한**<br/>&#x200B;이제 관리자는 사용자에게 Adobe Analytics MCP 서버에 대한 읽기 전용 액세스 권한을 부여할 수 있습니다. 새 [!UICONTROL MCP 읽기 전용 액세스] 권한 항목은 사용자에게 프로젝트, 세그먼트 또는 계산된 지표를 만들지 않고도 모든 읽기 전용 도구에 액세스할 수 있도록 합니다.<p>기존 [!UICONTROL MCP 액세스] 권한 항목의 이름이 [!UICONTROL MCP 전체 액세스]&#x200B;(으)로 변경되었습니다. 이 권한이 있는 사용자는 구성 요소를 만들거나, 변경하거나, 삭제하는 도구를 포함하여 모든 도구에 대한 액세스 권한을 유지합니다.</p><p>자세한 내용은 Adobe Analytics MCP 서버 설명서에서 [권한 설정](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)을 참조하십시오.</p> | | 2026년 10월 6일 |
| **여정 캔버스: 백분율 비교**<br/>&#x200B;여정을 이전 기간과 비교할 때 이제 새로운 [!UICONTROL 백분율 비교] 옵션을 활성화하여 각 노드, 화살표 및 폴아웃의 백분율 점수 변경을 표시할 수 있습니다. 이 기능은 여정의 사람 수가 날짜 범위 간에 다른 경우에도 비교가 정확하게 유지되므로 노드 간 유지나 폴아웃과 같은 비율을 비교할 때 유용합니다.<p>자세한 내용은 [여정 캔버스 시각화 구성](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)에서 &quot;백분율 비교&quot;를 참조하십시오.</p> | | 2026년 10월 19일 |
| **시각화에 있는 간결한 범례 레이블**<br/>&#x200B;이제 시각화 범례 레이블을 줄여서 한눈에 구분할 수 있습니다. [!UICONTROL 간결한 레이블] 설정은 모든 레이블이 공유하는 지표, 세그먼트, 차원 항목 또는 날짜 범위 이름을 제거하여 한 레이블을 다른 레이블과 구분하는 정보에 지능적으로 중점을 둡니다.<p>간결한 레이블 없이 모든 범례 레이블은 공유된 이름을 반복하므로 마우스를 가져갈 때만 차이가 표시되는 긴 레이블을 만들 수 있습니다.</p><p>간결한 레이블은 기본적으로 꺼져 있으며 스택 버전을 비롯한 영역, 막대, 콤보, 도넛, 막대 그래프, 가로 막대, 선 및 벤 시각화에 사용할 수 있습니다.</p><p>자세한 내용은 [간결한 레이블](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels)을 참조하십시오.</p> | | 2026년 10월 29일 |
| **구성 요소 및 프로젝트에 대한 설명을 자동으로 생성합니다.** <br/>이제 차원, 지표, 계산된 지표, 세그먼트 및 날짜 범위에 대한 설명을 자동으로 생성할 수 있습니다. 이는 Workspace 사용자가 특히 큰 구성 요소 라이브러리가 있는 조직에서 사용할 구성 요소를 이해하는 데 도움이 됩니다. <p>단일 구성 요소에 대한 설명을 생성하거나 동시에 여러 구성 요소에 대한 설명을 생성할 수 있습니다. 자세한 내용은 [자동으로 설명 생성](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions)을 참조하세요.</p><p>[프로젝트를 저장](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md)하거나 [프로젝트 정보 및 설정](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings)에서 Workspace 프로젝트에 대한 설명을 생성할 수도 있습니다.</p> | 2026년 10월 29일 | 2026년 11월 18일 |
| **Data Warehouse 보고서의 분류 데이터 개선**<br/> 이제 Data Warehouse 보고서에서 분류 데이터가 더 정확합니다. 이러한 개선 사항을 통해 Data Warehouse 보고서에서 다음과 같은 차이점을 발견할 수 있습니다.<ul><li>**이전에 분류 값을 보았던 빈 값**: 분류 세트에서 분류 값을 삭제하면 이제 Data Warehouse에 공백이 올바르게 표시됩니다. 이전에는 삭제된 분류 값이 이후 보고서에 계속 나타날 수 있었습니다.</li><li>**전체 분류 값 추가**: 경우에 따라 Data Warehouse은 이전에 여러 다른 분류 값 중 하나만 표시했습니다. 이제 Data Warehouse에 각 값이 표시됩니다.</li><li>**Analysis Workspace에서 분류 값이 다르게 표시될 수 있습니다(일반적이지 않음)**: Analysis Workspace은 연결된 모든 분류 값을 표시할 수 있지만 Data Warehouse은 단일 값을 표시합니다. 그 결과 Data Warehouse과 Analysis Workspace 간에 분류 값이 다를 수 있습니다.</li></ul><p>자세한 내용은 [Data Warehouse의 분류 차원](/help/export/data-warehouse/component-support.md#classifications)을 참조하십시오.</p> | 2026년 10월 14일 | 2027년 1월 |
| **Data Warehouse 세그먼트의 공간 처리 개선**<br/> Analysis Workspace과 더 가깝게 정렬하기 위해 이제 Data Warehouse은 세그먼트 값의 공간을 유지합니다. 여기에는 값의 시작, 중간 또는 끝에 있는 공백이 포함됩니다.<p>이전에는 Data Warehouse에서 공백을 다음과 같이 처리했습니다.</p><ul><li>세그먼트 값의 시작과 끝에 있는 공백이 제거되었습니다.</li><li>단어 사이의 공백은 &quot;포함&quot; 연산자에 대한 구분 기호로 처리되었으므로 각 단어는 별도의 값으로 평가되었습니다.</li><li>&quot;포함&quot; 연산자에 대해 공백만 포함된 값이 무시되었습니다.</li></ul><p>이 변경의 결과로, 세그먼트를 사용하는 일부 Data Warehouse 보고서는 다른 결과를 반환할 수 있습니다. 세그먼트에서 공백이 포함된 값을 사용하는 경우 해당 보고서가 예상한 결과를 반환하는지 확인하십시오.</p><p>자세한 내용은 [세그먼트 값의 공백](/help/components/segmentation/seg-reference/seg-operators.md#spaces)을 참조하십시오.</p> | | 2027년 1월 4일 |
| **Adobe Brand Visibility 통합**<br/> AI 기반 검색이 실제 웹 사이트 참여 및 비즈니스 성과로 이어지는 방식을 측정할 수 있도록 Adobe Brand Visibility을 조직의 Adobe Analytics 데이터와 연결합니다.<p>(설명서 링크는 추후 제공됩니다.)</p> | | TBD <br/>(원래 2026년 10월로 계획됨) |
| **CX Enterprise Coworker: 공동 작업자 채팅에서 Adobe Analytics 데이터 분석** <br/>Adobe CX Enterprise Coworker 채팅에서 이전에 Analysis Workspace에서만 가능했던 고급 데이터 분석을 수행할 수 있습니다. 동료 채팅은 Adobe Analytics 보고서 세트의 데이터에 액세스하여 해당 데이터를 탐색하고 자연어 프롬프트에 대한 답변을 얻을 수 있습니다.<p>자세한 내용은 Adobe CX Enterprise Coworker 설명서에서 [동료 채팅을 사용하여 데이터 분석](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/data-insights/analytics-overview)을 참조하십시오.</p> | 2026년 10월 2일 | 2026년 10월 29일<p>(원래 2026년 9월 25일로 계획됨)</p> |
| **CX Enterprise Coworker: Adobe Analytics 데이터에 대한 근본 원인 분석**<br/>&#x200B;동료 채팅에서 이제 지표가 변경되었다는 보고만 하지 않고 변경된 이유를 Adobe Analytics 보고서 세트에서 조사할 수 있습니다. 알려진 기간 동안 알려진 지표의 변경 사항에 대해 질문합니다(예: &quot;화요일에 매출이 급증한 이유는 무엇입니까?&quot;). Coworker Chat은 변경에 기여한 차원과 세그먼트를 표시합니다.<p>자세한 내용은 Adobe CX Enterprise Coworker 설명서에서 [비즈니스 성과 개요](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance)를 참조하십시오.</p> | 2026년 10월 13일 | 2026년 10월 29일 |
| **CX Enterprise Coworker: Analysis Workspace에서 시각화 열기**<br/>&#x200B;공동 작업자 채팅이 Adobe Analytics 데이터에서 시각화를 만들 때 이제 더 심층적인 분석과 더 세분화된 제어를 위해 새로운 Analysis Workspace 프로젝트에서 이를 열 수 있습니다. <p>자세한 내용은 Adobe CX Enterprise Coworker 설명서에서 [Analysis Workspace에서 시각화 열기](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace)를 참조하십시오.</p> | 2026년 10월 13일 | 2026년 10월 29일 |
| **CX Enterprise Coworker: Customer Journey Analytics으로 프로젝트 마이그레이션**<br/>&#x200B;이제 Coworker를 사용하여 Adobe Analytics 프로젝트 및 관련 구성 요소를 Customer Journey Analytics으로 마이그레이션할 수 있습니다. 공동 작업자는 프로젝트의 차원과 지표가 Customer Journey Analytics 데이터 보기에 매핑되어 있는지 확인하고 매핑되지 않은 차원은 매핑하도록 도와준 다음 Customer Journey Analytics에서 프로젝트를 다시 만듭니다. [!UICONTROL 구성 요소 마이그레이션] 권한이 있는 사용자는 관리자가 아니더라도 Coworker를 사용하여 프로젝트를 마이그레이션할 수 있습니다. <p>이전에는 Adobe Analytics 사용자 인터페이스 또는 Adobe Analytics 2.0 API를 통해서만 프로젝트를 마이그레이션할 수 있었습니다.</p><p>자세한 내용은 Adobe CX Enterprise Coworker 설명서에서 [Coworker를 사용하여 Adobe Analytics 프로젝트를 Customer Journey Analytics으로 마이그레이션](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja)을 참조하십시오.</p> | 2026년 10월 26일 | 2026년 10월 29일 |

### Adobe Analytics의 수정 사항

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map**: AN-510096, AN-503091, AN-496222, AN-493863, AN-494351
**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242 467910 510057
**분류**: AN-512607, AN-506741, AN-508162, AN-507906, AN-507909, AN-508517, AN-506222, AN-500535, AN-504169, AN-504585, AN-503092, AN-502917, AN-501788, AN-501783, AN-503575, AN-503860, AN-503165, AN-500962, AN-498807, AN-496198, AN-495622, AN-495205, AN-495819, AN-495341, AN-499745, AN-496967, AN-490948, AN-493498, an-498821, an-498768, an AN-498556, AN-510527, AN-509709, AN-506799, AN-512661, AN-498926, AN-496836, AN-467069, AN-466014, AN-493538, AN-406222, AN-349920, AN-510479, AN-514768, AN-504243, AN-512641, AN-514649, AN-496741, AN-406130, AN-, AN-
**데이터 피드 및 Data Warehouse**: AN-518742, AN-512188, AN-509486, AN-506156, AN-507875, AN-508572, AN-503189, AN-504152, AN-504273, AN-494765, AN-511676, AN-514109, AN-510039, AN-517925, AN-514104, AN-514133, AN-435001, AN-438439, AN-441914, AN-512233, AN-504171 502897 503551
**마이그레이션**: AN-504339, AN-505417
**내보내기**: AN-505906, AN-502102, AN-497063
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**보고**: AN-497784, AN-502251, AN-498998, AN-493268, AN-494748, AN-451383, AN-519210
**보고서 세트**: AN-512625, AN-506697, AN-495181, AN-499750, AN-510645, AN-502121, AN-466966
**예약된 보고서**: AN-512029, AN-498635, AN-494373, AN-493900
**세그먼테이션**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078
**기타**: AN-511521, AN-508173, AN-508526, AN-510535, AN-504260, AN-502125, AN-501895, AN-504002, AN-498558, AN-497014, AN-495628, AN-499726, AN-499399 510733

### Adobe Analytics 관리자에 대한 중요 공지 {#admin}

| 공지 | 추가 또는 업데이트 일자 | 설명 |
| --- | --- | --- |
| **데이터 피드의 DMA 데이터에 대한 변경 예정** | 2026년 12월 15일 | Nielsen은 데이터 피드와 관련된 DMA(Designated Market Area) 데이터에 대한 라이선스 약관을 업데이트했습니다. **2027년 3월 31일**&#x200B;부터 데이터 피드의 `geo_dma` 및 `m_geo_dma` 열은 Nielsen과 직접 라이선스 계약을 맺은 조직에 대해서만 채워집니다. 다른 모든 조직의 경우 기존 피드 구성이 계속 작동하도록 이러한 열이 데이터 피드에 남아 있지만 새로 배달된 파일에 빈 문자열(`""`)이 포함되어 있습니다.<p>이 변경 사항은 Analysis Workspace, Data Warehouse 또는 예약된 보고서의 DMA 데이터에는 영향을 주지 않습니다. 2027년 3월 31일 이전에 게재된 데이터 피드 파일은 변경되지 않습니다.</p><p>조직에서 데이터 피드의 DMA 데이터를 사용하는 경우, 2027년 3월 31일 이전에 Nielsen 라이선스 프로세스를 시작하여 중단을 방지하십시오.</p><p>Nielsen 라이선스를 받은 후 조직에 대해 DMA 데이터를 활성화하는 방법 등 자세한 내용은 [데이터 피드의 DMA 데이터](/help/export/analytics-data-feed/c-df-contents/dma-data.md)를 참조하십시오.</p> |

### 서비스 종료(EOL) 알림 {#eol}

| EOL 제품 또는 기능 | 추가 또는 업데이트 일자 | 설명 |
| --- | --- | --- |
| **이전 Report Builder** | 2025년 6월 18일 | 레거시 Report Builder 추가 기능은 2026년 6월에 사용이 중단되었습니다. 모든 사용자는 기존 통합 문서를 새로운 [Report Builder](/help/analyze/report-builder/rb-overview.md)로 업그레이드해야 합니다. 새로운 Report Builder는 Adobe Analytics와 Customer Journey Analytics 고객 모두에게 제공됩니다. 이는 [거의 동일한 기능](/help/analyze/report-builder/convert-workbooks.md#unsupported)과 더불어 여러 가지 편리하고 새로운 기능과 개선된 UI를 제공합니다. 업그레이드 프로세스를 용이하게 하기 위해 새로운 Report Builder에는 간편한 통합 문서 변환 기능이 포함되어 있습니다. 새로운 Report Builder는 Microsoft Store를 통해 다운로드할 수 있는 추가 기능으로만 제공됩니다. 대부분의 조직에서는 사용자에게 추가 기능을 제공하기 전에 내부 승인 절차를 거쳐야 합니다. 이 프로세스에 시간을 할애하고 지금부터 조직과 협력하여 EOL 날짜 전에 통합 문서를 업그레이드할 충분한 시간을 확보하십시오. |
| **Adobe Analytics API (버전 1.4)** | 2024년 7월 17일 | **2026년 8월 31일**&#x200B;에 다음 Analytics Legacy API 서비스가 수명이 종료되어 종료되었으며 이러한 서비스를 사용하여 빌드된 모든 통합이 더 이상 작동하지 않습니다.<ul><li>Adobe Analytics API (버전 1.4)</li><li>Adobe Analytics WSSE 인증</li></ul><p>Adobe Analytics API(버전 1.4)를 사용하는 통합은 [Adobe Analytics 2.0 API](https://developer.adobe.com/analytics-apis/docs/2.0/)로 마이그레이션되어야 하며 WSSE 통합은 [Adobe Developer Console](https://developer.adobe.com/console)의 OAuth 기반 인증 프로토콜로 마이그레이션되어야 합니다.</p><p>자주 묻는 질문에 대한 답변과 자세한 안내는 [Adobe Analytics 1.4 API EOL FAQ](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/)를 참조하십시오.</p> |

## AppMeasurement

AppMeasurement 릴리스에 대한 최신 업데이트는 [AppMeasurement 릴리스 정보](https://github.com/adobe/appmeasurement/releases)를 참조하십시오.

## 연기된 기능

| 기능 및 설명 | [롤아웃 시작](releases.md) | [일반 가용성](releases.md) |
| -----------|-----------|-----------|
| **스트리밍 미디어 서비스: 일정 데이터 지원** <br/>이제 과거 라이브 스트리밍 미디어 콘텐츠의 예약된 데이터를 업로드하여 시청자 수를 보다 쉽고 정확하게 추적할 수 있습니다.<p>다음은 일정 데이터 업로드가 지원되는 라이브 콘텐츠의 예입니다.</p><ul><li>FAST(무료 광고 지원 TV) 플랫폼</li><li>로컬 스트림</li><li>라이브 스포츠</li></ul><p>일정 데이터를 업로드하면 업로드 파일에서 지정한 시간 동안 실행된 개별 프로그램의 시청자 수 데이터를 추적할 수 있습니다. 특정 주제나 프로그램 세그먼트에 대한 시청자 수 데이터를 수집할 수도 있습니다.</p><p>이러한 기능은 스트리밍 미디어 컬렉션을 어떻게 구현하든 관계없이 사용할 수 있습니다.</p><p>이전에는 라이브 콘텐츠를 분석할 때 주어진 세션을 특정 프로그램에 정확하게 연결하는 것이 어려웠고, 주어진 세션을 개별 주제나 프로그램 세그먼트에 연결하는 것도 불가능했습니다.</p><p>자세한 내용은 [라이브 콘텐츠를 추적할 일정 데이터 업로드](https://experienceleague.adobe.com/ko/docs/media-analytics/using/media-use-cases/track-schedule-data)를 참조하십시오.</p> | 2025년 10월 29일 | TBD<p>(원래 2025년 10월 29일로 계획됨)</p> |


>[!MORELIKETHIS]
>
>* [2026년 이전 릴리스 정보](/help/release-notes/2026.md)
>* [Customer Journey Analytics 릴리스 정보](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html?lang=ko)
>* [스트리밍 미디어 서비스 릴리스 정보](https://experienceleague.adobe.com/ko/docs/media-analytics/using/release-notes/release-notes)
>* [Adobe CX Enterprise 제품](https://business.adobe.com/kr/products/adobe-experience-cloud-products.html)의 최신 릴리스 업데이트

