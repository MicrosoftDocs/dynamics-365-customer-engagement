---
title: View the Customer Knowledge Management Agent dashboard
description: The Customer Knowledge Management Agent dashboard shows how the agent processes each record. Filter by outcome, review generated articles, and export data for audits.
author: Soumyasd27
ms.author: sdas
ms.reviewer: Soumyasd27
ms.topic: how-to
ms.date: 12/03/2026
ms.custom: bap-template
---

# View the Customer Knowledge Management Agent dashboard

Use the Customer Knowledge Management Agent dashboard to track every record that Customer Knowledge Management Agent processes across all your knowledge article automation plans. Use search, filters, and sorting to review historical processing activity, understand why a record did or didn't result in a knowledge article, and review the articles that the agent creates or updates.

## Prerequisites

- You have the **System Administrator** role or the **Customer Service Manager** role.
- You configured and activated at least one knowledge article automation plan.
- Customer Knowledge Management Agent processed at least one record.

## View the dashboard

1. In Copilot Service admin center, go to **Support experience** > **Knowledge**.
1. Select **Manage** for **Customer Knowledge Management Agent**. The **Customer Knowledge Management Agent** page appears.
1. In the **Knowledge Automation Plan** section of the **Customer Knowledge Management Agent** page, select an active plan to monitor agent's activity for the specific plan.

    The plan details appear, including **Knowledge Coverage Impact**, **Articles Summary**, and **Processed records**.

## Dashboard details

To view the processed records across all plans on the plan page, select the **Customer Knowledge Management Agent Dashboard** link.

### Processed records

The **Processed records** grid lists each record that the agent processed. By default, the grid is sorted by **Processed On**, with the most recent records first.

| Column | Description |
|---|---|
| **Plan name** | The plan that processed the record. Select the plan name to open the plan.|
| **Record processed** | The source record that the agent analyzed, such as a case. |
| **Outcome** | The result of processing the record. Learn more in [Outcome values](#outcome-values). |
| **Knowledge Article Title** | The title of the article that the agent created or updated, or the existing article that already covers the content. |
| **Processed On** | The date and time when the agent processed the record. |

### Outcome values

The dashboard displays one of the following outcomes for each processed record.

| Outcome | Description |
|---|---|
| **Already covered** | No article was created or updated because relevant knowledge already exists. This status also appears when article updates are turned off or when the existing content is stored in an external source.|
| **Article created** | A new knowledge article is created from the source record. The article might still get rejected in quality check and not be saved. |
| **Article updated** | An existing knowledge article is updated with information from the source record. |
| **Not relevant** | The source record doesn't meet the plan's eligibility filters. |
| **Quality check rejected** | The content didn't meet the requirements to create or update an article. For example, the record doesn't have enough information, doesn't include a useful response, or contains inappropriate content. |
| **Processing error** | Processing didn't complete because of a technical error. |

### Filter and search records

Use the available controls to narrow dashboard results:

- **All plans**: View records processed by a specific plan or across all plans.
- **All records**: Filter records by record type.
- **All outcomes**: Display records with a specific outcome.
- **Search**: Search for records, plans, or knowledge articles.
- **Sort**: Sort results by any column, such as processing date.

### Review article activity

Select a knowledge article title in the grid to open and review the corresponding article. Review the article to:

- Verify newly generated content.
- Review updates applied to existing articles.
- Assess the quality and relevance of generated knowledge.

### Export dashboard data

Use the **Export** option to export dashboard activity data for reporting, auditing, or analysis purposes.

## Related information

[Review knowledge articles created by the Customer Knowledge Management Agent](../use/admin-km-agent-review.md#review-knowledge-articles-created-by-the-customer-knowledge-management-agent)  
[Use knowledge insights for Customer Knowledge Management Agent](../use/admin-km-agent-insights.md#use-knowledge-insights-for-customer-knowledge-management-agent)
