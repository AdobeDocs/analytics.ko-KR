---
title: 데이터 피드의 DMA 데이터
description: 데이터 피드에서 Nielsen DMA 데이터에 대한 향후 변경 사항과, 귀사에서 Nielsen에 대한 라이선스를 보유하고 있는 경우 DMA 데이터를 계속 받는 방법에 대해 알아보십시오.
feature: Data Feeds
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b7bde4b2df8a34316d8c55ed2a42f8c3fdbeec89
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 1%
---
# 데이터 피드의 DMA 데이터

Nielsen은 데이터 피드와 관련된 DMA(Designated Market Area) 데이터에 대한 라이선스 약관을 업데이트했습니다. **2027년 3월 31일**&#x200B;부터 데이터 피드의 이벤트 수준 DMA 데이터는 조직에 Nielsen과 직접 사용권 계약이 있는 경우에만 채워집니다. 이 변경 사항은 비즈니스 프로세스에 영향을 줄 수 있습니다.

>[!IMPORTANT]
>
>기존 데이터 파이프라인을 변경하려면 계획이 필요할 수 있습니다. DMA 데이터에 대한 다운스트림 종속성을 평가하고, 필요한 경우 2027년 3월 31일 이전에 Nielsen과의 라이선스 프로세스를 완료하여 중단을 방지하십시오. [데이터 피드에서 DMA 데이터 수신 유지](#keep-receiving-dma-data)를 참조하십시오.

## 변경 사항 {#changing}

2027년 3월 31일부터 다음 데이터 피드 열은 Nielsen과 직접 라이선스 계약을 맺은 조직에 대해서만 채워집니다.

* `geo_dma`
* `m_geo_dma`

직접 라이선스 계약이 없는 조직의 경우 이러한 열은 데이터 피드에 남아 있으므로 기존 피드 구성 및 스키마가 계속 작동합니다. 그러나 새로 배달된 데이터 피드 파일에서 이러한 열에는 DMA 값 대신 빈 문자열(`""`)이 포함되어 있습니다.

## 변경되지 않는 사항 {#not-changing}

* **Analysis Workspace, Data Warehouse 및 예약된 보고서의 DMA 데이터:** 이러한 도구의 DMA 데이터는 영향을 받지 않습니다. 계속 사용하는 데 Nielsen에서 추가 라이선스가 필요하지 않습니다.
* **이전에 배달된 데이터 피드 파일:** 2027년 3월 31일 이전에 배달된 데이터 피드 파일에 DMA 값이 계속 포함됩니다. 파일은 게재 후 변경되지 않습니다.

## 데이터 피드에서 DMA 데이터 수신 유지 {#keep-receiving-dma-data}

다음 단계를 완료하여 조직에서 데이터 피드의 DMA 데이터가 필요한지 여부를 확인하고 필요한 경우 2027년 3월 31일 이후에도 계속 데이터를 수신하십시오.

### 1단계: DMA 데이터 사용 여부 확인

조직에서 데이터 피드를 사용하는 방법을 검토하고 다운스트림 프로세스 또는 쿼리가 `geo_dma` 또는 `m_geo_dma` 열에 의존하는지 여부를 확인합니다.

* DMA 데이터를 사용하는 경우 [2단계](#obtain-license)를 계속합니다.
* DMA 데이터가 필요하지 않은 경우 이러한 열이 비어 있을 때 데이터 피드가 올바르게 작동하는지 확인하십시오.

### 2단계: Nielsen에서 라이센스 받기 {#obtain-license}

사용 사례에 대한 라이선스 DMA 데이터에 대해 논의하려면 Nielsen 담당자에게 문의하거나 [nielsendma@nielsen.com](mailto:nielsendma@nielsen.com)(으)로 전자 메일을 보내십시오.

서비스 중단을 방지하기 위해 2027년 3월 31일 이전에 이 프로세스를 시작하십시오.

### 3단계: Adobe으로 Nielsen 라이선스 확인

Nielsen과의 계약이 체결되면 [고객 지원 센터에 문의](https://experienceleague.adobe.com/ko?support-solution=Analytics#support)합니다. 그런 다음 Adobe에서 조직에 대해 DMA 데이터를 활성화할 수 있습니다.

DMA 데이터가 활성화되면 새로 배달된 데이터 피드 파일에서 `geo_dma` 및 `m_geo_dma` 열이 계속 채워집니다.

이 변경 사항이 구현에 미치는 영향에 대한 질문이 있는 경우 Adobe 계정 팀에 문의하십시오.
