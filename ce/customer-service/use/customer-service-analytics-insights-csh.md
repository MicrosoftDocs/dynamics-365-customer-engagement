---
title: Customer Service dashboards
description: Learn about the various dashboards and reports for historical operational metrics and KPIs to manage contact centers.
ms.date: 11/30/2026
ms.topic: overview
author: lalexms
ms.author: laalexan
ms.reviewer: laalexan
search.audienceType: 
  - admin
  - customizer
  - enduser
ms.custom: 
  - dyn365-customerservice
ms.collection: get-started
feedback_product_url: https://experience.dynamics.com/ideas/categories/list/?category=a7f4a807-de3b-eb11-a813-000d3a579c38&forum=b68e50a6-88d9-e811-a96b-000d3a1be7ad
---

# Customer Service dashboards

The insights dashboards for Customer Service contain various charts and metrics to help you understand the factors that can improve customer service for your organization. Key performance indicators and visual breakdowns of your organization's support cases are coupled with AI-generated insights on cases that contribute to overall trends.

The Customer Service dashboards give you a performance summary and detailed reports on cases and customer service representatives (representatives). You can make changes to the visual display of the dashboards and also save your personalized views as bookmarks.

## Manage dashboards

Learn how to manage the dashboards in [Manage historical analytics reports in Customer Service](../administer/configure-cs-historical-analytics-csh.md).

## Customer Service historical analytics reports

The following dashboard reports are available for Customer Service historical analytics:

### Summary

The Summary dashboard gives you a broad overview of the customer service experience in your organization. Learn more in [Summary dashboard](summary-dashboard-cs.md).

### Agent

The Agent dashboard shows charts and KPIs for individual service representatives and overall representative performance. Learn more in [Agent dashboard](agent-dashboard-cs.md).

## Access the dashboards

[!INCLUDE[cc-navigation](../../includes/cc-navigation-cs.md)]

## Filter information displayed on dashboard

Use the filters to drill down to KPIs across the dashboard. Adjust the filters based on the insights that you're looking for. The available filters include **Duration**, **Channel**, **Queue**, **Agent**, and **Time zone**.

Optionally, you can also add the **Business Unit** filter, which provides a consistent way to focus on a single business unit or compare multiple units. To add this filter, use data model customization or adjust the visual under data measure for the **DimBusinessUnit** dimension. The **Business Unit** filter doesn't grant extra access. It only filters the data that users can already view based on their security roles and the business unit hierarchy. If a user doesn't have permission to view a business unit's data, selecting that business unit doesn't display any information.

## Reports refresh and data retention

Historical analytics reports don't show real-time data. Data is processed in a scheduled refresh, so recent activity appears in the reports only after the next refresh finishes. The following table summarizes how often data refreshes, how to check when data was last updated, and how long data is kept.

| Item | Details |
|------|---------|
| **Refresh frequency** | Data refreshes once every 24 hours. You can't change the refresh schedule or start a refresh on demand. |
| **Last updated** | The **Last updated** timestamp on each report page shows when the latest data was included in the report. The timestamp uses the time zone set in your user preferences. |
| **Availability during refresh** | Reports remain available while data refreshes. |
| **Inactive environments** | If an organization isn't used for 30 days, data refresh pauses. After 60 days of inactivity, the analytics feature is deprovisioned for the organization. |
| **Data retention** | Data is stored for 24 months. |

To view the documentation for a report, select the **About this report** link on the report.

## Supported tables

The following tables are used for Customer Service historical analytics:

- incident
- incidentresolution
- appmodule
- organization
- msfp_surveyresponse
- msfp_question
- msfp_questionresponse
- queue
- queueitem
- subject
- systemuser

> [!NOTE]
> A report might be blank if you customized any of the listed tables or aren't using the out-of-the-box tables.

## Related information

[Use and customize analytics and insights](../administer/analytics_overview.md)  
[Configure analytics and insights dashboards](../administer/configure-customer-service-analytics-insights-csh.md)  
[Manage bookmarks for reports](manage-bookmarks.md)  
[Customize visual display](customize-reports.md#customize-visual-display)  
[Customize data models of historical and real-time analytics reports](../administer/model-customize-reports.md)  
[Tracked keywords in Dynamics 365 Sales](../../sales/dynamics365-sales-insights-app-home-page.md#tracked-keywords)  

[!INCLUDE[footer-include](../../includes/footer-banner.md)]
