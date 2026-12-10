---
title: Adobe Analytics에서 봇 제거
description: Adobe Analytics에서 봇을 제거하는 방법
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1083'
ht-degree: 35%
---
# Adobe Analytics에서 봇 제거

Adobe Analytics은 보고에서 보트 트래픽을 제거하는 여러 옵션을 제공합니다.

## 보트 규칙 사용

표준 및 사용자 정의 보트 필터링 방법은 모두 **[!UICONTROL Analytics]** > **[!UICONTROL 관리]** > **[!UICONTROL 보고서 세트]** > **[!UICONTROL 설정 편집]** > **[!UICONTROL 일반]** > **[!UICONTROL 보트 규칙]**&#x200B;에서 지원됩니다.

| 규칙 유형 | 설명 |
|--- |--- |
| 표준 IAB 봇 규칙 | **[!UICONTROL IAB 보트 필터링 규칙 사용]**&#x200B;을 선택하면 [IAB](https://www.iab.com/) (International Advertising Bureau) International Spiders &amp; Bots List를 사용하여 보트 트래픽을 제거합니다. 대부분의 고객은 최소한 이 옵션을 선택합니다. |
| 사용자 정의 보트 규칙 | 사용자 에이전트, IP 주소 또는 IP 범위를 기반으로 하여 사용자 정의 봇 규칙을 정의하고 추가할 수 있습니다. |

자세한 내용은 [보트 규칙 이해 및 구성](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md)을 참조하십시오.

## Edge Network 보트 점수 사용 {#edge-bot-score}

Adobe Experience Platform Edge Network을 통해 Adobe Analytics으로 데이터를 전송하는 경우 [데이터스트림 보트 감지](https://experienceleague.adobe.com/ko/docs/experience-platform/datastreams/bot-detection)를 사용할 수도 있습니다. 데이터 스트림 봇 탐지는 각 이벤트에 `0`부터 `1`까지의 봇 점수를 추가합니다. 여기서 `0`은(는) 이벤트가 봇 트래픽으로 간주되지 않음을 의미합니다. 데이터 스트림 구성에 따라 점수에는 이벤트가 봇에서 발생한다는 Edge Network의 확신성을 반영하는 십진수 값이 포함될 수 있습니다.

Edge Network을 통해 전송된 Analytics 데이터는 두 시스템을 모두 거칩니다. 데이터스트림 보트 감지가 보트 점수를 추가한 다음 Analytics가 보고서 세트의 [보트 규칙](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md)을 적용합니다. Analytics 보트 규칙은 보트 점수를 사용하지 않으므로 점수는 보고에서 데이터를 스스로 제거하지 않습니다. Analytics 보트 규칙은 이미 일치하는 히트를 제거하므로 보트 점수는 신호 기반 감지 또는 데이터스트림 보트 감지 규칙으로 플래그가 지정된 이벤트와 같이 해당 규칙이 포착하지 못하는 트래픽에 가장 유용합니다. 보고에서 봇 점수를 사용하려면 다음을 수행하십시오.

1. 컨텍스트 데이터 변수 `a.x.botdetection.score`을(를) eVar에 복사하는 [처리 규칙](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md)을(를) 만듭니다. `botDetection.score`이(가) Analytics에서 자동으로 매핑하는 [XDM 필드 중 하나가 아니기 때문에 점수가 이 컨텍스트 데이터 변수로 도착합니다](/help/implement/aep-edge/xdm-var-mapping.md).
1. eVar의 [설정](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md)에서 **[!UICONTROL 다음 시기 이후에 만료]**&#x200B;을(를) **[!UICONTROL 히트]**(으)로 설정하여 각 점수가 발생한 이벤트에만 적용되도록 합니다.
1. 보트 트래픽으로 간주되는 보트 점수 값을 제외하는 [세그먼트를 만듭니다](/help/components/segmentation/segmentation-workflow/seg-build.md). 세그먼트를 Analysis Workspace 프로젝트에 적용하거나 [가상 보고서 세트](/help/components/vrs/vrs-about.md)에서 사용하여 모든 보고에서 해당 트래픽을 제거하십시오.

>[!TIP]
>
>eVar 값은 텍스트이므로 세그먼트가 보트 점수를 숫자로 비교할 수 없습니다. 대신 **[!UICONTROL equals]** `1` 또는 **[!UICONTROL 다음으로 시작]** `0.9`과(와) 같은 텍스트 연산자를 사용하십시오.

일치하는 보트 또는 규칙의 이름도 보고하려면 `a.x.botdetection.name`을(를) 두 번째 eVar에 매핑합니다.

## Adobe 도구의 조합 사용

또한 보트가 빠르게 변형되기 때문에 Adobe는 적절하게 정기적으로 조합해서 사용하면 이런 데이터 품질의 장애물을 제거하는 데 도움이 되는 몇 가지 강력한 기능도 제공합니다. 이러한 기능에는 방문자 ID 서비스, 세그먼테이션, Data Warehouse, 고객 속성 및 가상 보고서 세트가 있습니다. 이러한 도구를 활용하는 방법에 대한 개요입니다.

### 1단계: 방문자의 ECID를 새로 선언된 ID에 전달 {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

시작하려면 [사람 핵심 서비스](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=ko)에서 새로 선언된 ID를 만듭니다. 방문자의 ECID를 새로 선언된 ID로 전달합니다. Adobe Experience Platform의 [태그](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=ko)를 사용하면 이 작업을 빠르고 쉽게 수행할 수 있습니다. 선언된 ID에 &quot;ECID&quot;라는 이름을 사용하겠습니다.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

다음은 데이터 요소를 통해 이 ID를 캡처하는 방법입니다. IMS 조직 ID를 데이터 요소에 올바르게 채워야 합니다.

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

이 데이터 요소가 설정되면 [다음 지침](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=ko)에 따라 Adobe Experience Platform의 태그를 사용하여 선언된 ID를 ECID 도구에 전달합니다.

### 2단계: 세그먼테이션을 사용하여 보트 식별

이제 방문자의 ECID가 선언된 ID에 전달되었으므로 [Analysis Workspace의 세그먼테이션](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md)을 사용하여 보트처럼 행동하는 방문자를 식별할 수 있습니다. 봇은 단일 액세스 방문, 비정상적인 사용자 에이전트, 알 수 없는 장치/브라우저 정보, 레퍼러 없음, 새 방문자 수, 비정상적인 랜딩 페이지 등의 비헤이비어로 정의됩니다. Workspace 드릴다운 및 세그먼테이션의 기능을 사용하여 IAB 필터링 및 보고서 세트 보트 규칙을 회피하는 보트를 식별합니다. 다음은 사용할 수 있는 세그먼트의 스크린샷의 예입니다.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### 3단계: Data Warehouse를 통해 세그먼트에서 모든 [!DNL ECIDs] 내보내기 {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

세그먼트를 사용하여 보트를 식별했으므로 다음 단계는 Data Warehouse을 사용하여 이 세그먼트와 연결된 모든 ECID를 추출하는 것입니다. 이 스크린샷은 [Data Warehouse](/help/export/data-warehouse/data-warehouse.md) 요청을 설정하는 방법을 보여 줍니다.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

[!UICONTROL Experience Cloud 방문자 ID]를 차원으로 사용하고 &#39;보트&#39; 세그먼트를 적용해야 합니다.

### 4단계: 이 목록을 다시 Adobe에 고객 속성으로 전달

Data Warehouse 보고서가 도착하면 내역 데이터에서 필터링해야 하는 ECID 목록이 제공됩니다. 이러한 ECID를 복사하여 ECID 열과 봇 플래그 열만 있는 빈 .CSV 파일에 붙여넣습니다.

* **ECID**: 이 열 헤더가 위에서 선언한 새 ID에 지정한 이름과 일치하는지 확인합니다.
* **보트 플래그**: &#39;보트 플래그&#39;를 사용자 특성 스키마 차원으로 추가합니다.

이 .CSV 파일을 사용자 특성 가져오기 파일로 사용한 다음 이 [블로그 게시물](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers)에 설명된 대로 보고서 세트를 사용자 특성에 구독합니다.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### 5단계: 새 사용자 특성을 활용하는 세그먼트 만들기

데이터 세트가 처리되어 Analysis Workspace에 통합되면 새로운 &quot;보트 플래그&quot; 고객 속성 차원과 [!UICONTROL 제외] 컨테이너를 활용하는 세그먼트를 한 개 더 생성합니다.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### 6단계: 이 세그먼트를 가상 보고서 세트 필터로 사용

마지막으로 이 세그먼트를 사용하는 [가상 보고서 세트](/help/components/vrs/vrs-about.md)를 만들어 식별된 보트를 필터링합니다.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

이렇게 새로 세그먼트화된 가상 보고서 세트는 식별된 보트가 제거되어 데이터 세트가 완전히 깨끗해집니다.

### 7단계: 2~4단계를 정기적으로 반복 수행

정기적으로 예약된 분석을 수행하기 전에 적어도 월별 미리 알림을 설정하여 새 봇을 식별하고 필터링합니다.

>[!MORELIKETHIS]
>
>* [향상된 봇 차단(1부): 기본 사항](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=ko)
>* [향상된 보트 차단(2부): 보트 식별 및 CIDR 활용](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=ko)
>* [향상된 봇 차단(3부): 히트 관리자](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=ko)

