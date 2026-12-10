---
title: 다양한 봇 제외 방법 비교
description: 봇을 제외하는 다양한 방법을 비교할 수 있습니다.
exl-id: c54ba98a-b396-479e-bfe8-dc6211b26f61
role: Admin
feature: Bot Removal
TQID: 'https://experienceleague.adobe.com/lbb7D0NNvtqw-65JRgT-K7I1k0lBw2ekfcoOTAmbQi0'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 39%
---
# 다양한 봇 제외 방법 비교

다음 표는 봇을 제외하는 다양한 방법과 어떻게 서로 비교하는지를 보여 줍니다.

| 메서드 | 보트 규칙 | IP 주소로 제외 | 고객 속성 | 세그먼테이션 | 서드파티 채점 + 세분 | Edge Network 봇 스코어 + 세그멘테이션 | 런타임 시 봇에 대한 서버 호출 억제 | 사용자 지정 DB VISTA 규칙 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **데이터 제외 방법 설명** | 사용자 에이전트, IP 주소 또는 IP 주소 범위를 기준으로 제외 | IP 주소 | ECID를 봇으로 식별하는 고객 속성의 플래그 | 봇 행동을 기반으로 알려진 봇을 식별하는 Analytics 세그먼트의 기준 | [Perimeter X](https://www.perimeterx.com) 또는 [Akamai Bot Manager](https://www.akamai.com/us/en/products/security/bot-manager.jsp)와 같은 서드파티는 봇일 가능성에 대한 점수를 각 페이지 보기에 할당합니다. 점수가 Analytics로 전송되고 세그먼트는 점수에 따라 데이터를 필터링하는 데 사용될 수 있습니다. | 데이터스트림 보트 감지는 Edge Network을 통해 전송된 각 이벤트에 보트 점수를 추가합니다. 처리 규칙은 점수를 eVar에 복사하며, 세그먼트를 사용하여 점수를 기반으로 데이터를 필터링할 수 있습니다. [Edge Network 봇 점수 사용](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score)을 참조하세요. | 클라이언트측 논리는 봇에 대한 Analytics 서버 호출 실행을 중지합니다. | VISTA 규칙은 특정 기준을 충족하는 봇의 트래픽을 별도의 보고서 세트로 이동합니다. |
| **보고에 봇 이름을 사용할 수 있습니까?** | 예 | 아니요 | 아니요 | 아니요 | 아니요 | 예. 보트 이름도 eVar에 매핑하는 경우 | 아니요 | 예 |
| **봇이 어떤 페이지를 방문하는지 확인할 수 있습니까?** | 예 | 아니요 | 아니요 | 아니요 | 예 | 예 | 아니요 | 예 |
| **봇에 대한 서버 호출 비용이 발생합니까?** | 예 | 예 | 예 | 예 | 예 | 예 | 아니요 | 예 |
| **데이터 피드에서 봇 데이터를 사용할 수 있습니까?** | 아니요 | 아니요 | 예 | 아니요 | 예 | 예 | 아니요 | 예 |
| **실제 서버 호출인 것처럼 봇 트래픽을 보고할 수 있습니까?** | 아니요 | 아니요 | 예 | 예 | 예 | 예 | 아니요 | 아니요 |
| **데이터 세트에서 데이터를 소급하여 제거할 수 있습니까?** | 아니요 | 아니요 | 예, 선언된 ID가 구현되면 | 예 | 예, 점수가 구현되면 | 예. 점수가 eVar에 매핑되면 | 아니요 | 아니요 |
| **기준에 순방문자 수 제한이 적용됩니까?** | 아니요 | 아니요 | 아니요 | 예 | 아니요 | 아니요 | 아니요 | 아니요 |
| **추가 비용이 발생합니까?** | 아니요 | 아니요 | 아마도, Analytics SKU에 따라 | 아니요 | 예 | 아니요 | 아니요 | 예 - VISTA 규칙 구현 및 유지 비용 |
