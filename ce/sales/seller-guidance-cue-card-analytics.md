---
title: View cue card analytics (preview)
description: Learn how to use cue card analytics to monitor seller reach, card usage, and content freshness for AI-powered seller guidance in Dynamics 365 Sales.
ms.date: 11/30/2026
ms.update-cycle: 180-days
ms.topic: how-to
ms.service: dynamics-365-sales
search.app: salescopilot-docs
ms.collection: bap-ai-copilot
author: lavanyakr01
ms.author: lavanyakr
ms.reviewer: lavanyakr
ai-usage: ai-assisted
---

# View cue card analytics (preview)

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

Use cue card analytics to see which cue cards sellers receive, how often they see them, and when cards were last updated. Use these insights to identify cards that might need attention. For example, review an older card that sellers see often, or investigate why an approved card has few recorded presentations.

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-note-d365.md)]

## Open cue card analytics

1. [Open seller guidance settings](configure-seller-guidance-agent.md#open-seller-guidance-settings).

1. Select **Insights**, next to **Cue cards**.  

   :::image type="content" source="media/seller-guidance-insights.png" alt-text="Screenshot of the Seller Guidance Insights page.":::

You need permission to read seller guidance insights and cue cards. If the **Insights** tab isn't available, contact your administrator to [grant you editor access](configure-seller-guidance-agent.md#grant-access-to-a-sales-manager).


### Understand the reporting period and metrics

The Insights feature reports on the last 30 completed days in Coordinated Universal Time (UTC) and compares them with the preceding 30 days. The current UTC day isn't included, and the reporting period is set automatically. For example, a report opened on October 31 covers October 1 through 30 and compares it with September 1 through 30. Period boundaries are at midnight UTC.

A *presentation* is a recorded showing of a card. Showing the same card three times counts as three presentations but only one unique card.

| Summary metric | What it tells you | Example |
|---|---|---|
| **Avg. cards per guided call** | Total presentations divided by the number of calls with recorded guidance. The comparison shows the percentage change in this average from the previous period. | 120 presentations across 40 guided calls gives an average of 3 cards per guided call. If the previous average was 2, the increase is 50%. |
| **Sellers who saw guidance** | Number of distinct sellers who received at least one card. The supporting text shows average presentations per seller, and the comparison shows the change in seller count. | If 20 sellers received 120 presentations, the seller count is 20 and the average is 6 presentations per seller. If 16 sellers received guidance previously, the seller count increased by 4. |
| **Unique cards shown** | Number of distinct cards shown at least once, displayed alongside the total number of approved cards. Repeat showings don't increase the unique-card count. The comparison shows the change in that count. | If 10 different cards were shown 120 times and the library has 25 approved cards, the metric shows 10 unique cards out of 25 approved cards. If 8 unique cards were shown previously, the count increased by 2. |

Comparisons are calculated before values are rounded for display. Use the summary to understand reach and activity. A higher presentation count doesn't, by itself, show that a card improved a sales outcome.

> [!IMPORTANT]
> Usage and reach help you manage your card library. They don't measure card effectiveness, seller performance, conversion, win rate, or revenue impact.

### Explore guidance reach over time

Use **Guidance reach over time** to compare activity throughout the reporting period.

:::image type="content" source="media/seller-guidance-reach-overtime.png" alt-text="Screenshot of the Guidance reach over time chart.":::

| Chart element | Meaning |
|---|---|
| Gray bars: **Total cards shown** | All presentations in the week, including repeat showings. |
| Blue bars: **Unique cards** | Different cards shown in the week. These cards are part of the total, not added to it. |
| Purple line: **Sellers reached** | Different sellers who received guidance in the week. Read this against the right-hand axis. |

Weeks are consecutive seven-day periods starting on the first day of the report, not calendar weeks. The final week contains only two days and uses a dashed style. Don't compare that shorter period directly with a full week.

Don't add weekly unique-card or seller counts to calculate a period total: the same card or seller can appear in multiple weeks. Hover over a chart point or use **Tab** to focus it for dates and values. Select **View chart data** for a table of values and exact UTC date ranges.

### Compare changes in card usage

The **What's changing - Top 10 movers** section shows how individual cards' presentation counts changed between reporting periods. This information helps you identify which cards are gaining or losing traction among sellers.

:::image type="content" source="media/seller-guidance-top-ten.png" alt-text="Screenshot of the Compare card usage section.":::

| Metric or label | Meaning |
|---|---|
| **Card** | Highlights cards with the largest percentage increases or decreases from the previous period, ranked by the size of the percentage change in either direction. |
| **Change** | Current presentation count minus the previous count. |
| **% change** | Change divided by the previous count, multiplied by 100. A high percentage can come from a small starting count, so check **Previous** and **Current** too. |
| **Previous** / **Current** | Presentation counts in the previous and current reporting periods. |
| **New** | No presentations were recorded in the previous period. This condition doesn't necessarily mean the card was recently created. |

### Explore the card list

Use the **Card reach, change, and freshness** section to review the performance and details of individual cards. This information helps you understand which cards are shown to sellers and how sellers interact with them.

:::image type="content" source="media/seller-guidance-card-list.png" alt-text="Screenshot of the Card reach, change, and freshness section.":::

| Column | Meaning |
|---|---|
| **Card** | The card's current title. Hover over or focus a shortened title to read it in full. |
| **Type** / **Product** | The card's current guidance type and associated product. |
| **Times shown** | Presentations during the current period, including repeat showings. |
| **Change** | The difference in presentation count from the previous period, not the percentage change. |
| **Sellers who saw it** | Different sellers who received this card during the current period. |
| **Last updated** | Days since the card record was last updated. Approval or status changes can affect this date; it doesn't always mean the guidance text was edited. |

#### Sort, group, and filter cards

In **List** view, open a column's down-arrow menu to:

- **Sort**: Sorts text alphabetically or numbers from smallest to largest, or in reverse order. For **Last updated**, the smallest value is the most recent update.
- **Group by**: Group by **Type** or **Product**. Select a group heading to collapse or expand it. You can group by one field at a time. Group counts include all matching cards. To remove grouping, select the **X** on **Grouped by** or **Remove grouping** in the column menu.
- **Filter**: Filter values. Enter or select values, and then select **Apply**. Use the **Column** list to choose another field.

> [!NOTE]
> Filters apply to **List** and **Quadrant** only, not summary metrics or other sections. Add filters in **List**; edit existing filter labels in either view. Grouping applies only to **List** and is restored when you return from **Quadrant**.

:::image type="content" source="media/seller-guidance-sort-filter-group.png" alt-text="Screenshot of the sort, filter, and group by options in the Seller Guidance Insights page.":::

#### Compare usage and update age

Select **Quadrant** at the top-right of **Card reach, change, and freshness** to identify frequently shown cards that you didn't update recently.

:::image type="content" source="media/seller-guidance-compare-card-age.png" alt-text="Screenshot of the Compare usage and update age section.":::

| Chart element | Meaning |
|---|---|
| Horizontal axis | Days since the card was last updated. Older updates appear farther to the right. |
| Vertical axis | Presentations during the reporting period. More frequently shown cards appear higher. |
| Vertical reference line | The selected **Review age**: 30, 60, 90, or 180 days. The default is 90. |
| Horizontal reference line | Average presentations per card among all cards shown during the period. Cards with no presentations don't lower this average. |
| Orange diamond | An approved card at or beyond the selected review age and above the report-wide presentation average. |
| Blue circle | Another approved card with a known update age. |

The presentation average doesn't change when you filter cards or switch views. For example, 320 presentations across 30 cards gives an average of 10.7. At a **Review age** of 90 days, a card updated 104 days ago and shown 20 times meets both review criteria.

Hover over a point or use **Tab** to focus it. The tooltip shows the title, update age, presentations, and whether the card meets the review criteria. Cards with the same age and presentation count share a point; the tooltip lists every card.

**Quadrant** includes only currently approved cards with a known update age. The message below the chart explains omissions. The list and review table can include cards that aren't currently approved, so their counts can differ.

### Review older cards with high reach

Use **Older updated cards with high reach** as a review shortlist. It includes cards at or beyond the selected **Review age** with presentations above the unrounded average among all cards shown. This table uses the full report data, not just the filtered view.

| Column | Meaning |
|---|---|
| **Times shown** | Presentations for the card during the reporting period. |
| **Share of total shown** | The card's presentations as a share of all presentations, not just those in the review table. |
| **Last updated** | Days since the card record was last updated. |
| **Days past review** | Update age minus the selected review age. A card exactly at the threshold can appear with 0 days past review. |

Use the criteria to prioritize a review, not to decide automatically that content is out of date. Return to **Cue cards** to review accuracy, source material, competitor details, and talk tracks, and update content as needed.

### Understand seller reach and delivery surfaces

The **How much guidance sellers get** section summarizes the reach of guidance to sellers, including the number of sellers who saw guidance, the average and median number of cards shown per seller, and the maximum and minimum presentations received by any included seller.

:::image type="content" source="media/seller-guidance-reach.png" alt-text="Screenshot of the Seller reach section.":::

| Metric | Meaning |
|---|---|
| **Sellers who saw guidance** | Different sellers who received a card. |
| **Average cards shown per seller** | Total presentations divided by sellers who received guidance. Repeat showings count. |
| **Average unique cards seen per seller** | Average number of different cards each seller received. Each card counts once per seller. |
| **Median cards shown per seller** | The middle seller's presentation count. For an even number of sellers, it's the average of the two middle counts. |
| **Maximum** / **Minimum** | The most and fewest presentations received by any included seller. |

In **Where guidance was shown**, the stacked bar shows each delivery surface's share of presentations, and the table shows the weekly breakdown. Surface labels are identifiers recorded by the calling experience and might differ from display names used elsewhere. **Unknown surface** means that information isn't available.

Surface shares count presentations, not unique sellers or calls. One seller can receive cards on multiple surfaces.

### Interpret results and troubleshoot

Before you interpret results and troubleshoot, keep in mind the following considerations:

- Metrics reflect available guidance records. Missing or older records can affect counts and comparisons. Reporting dates use when a record was created, which can differ from when a card was displayed.

- Titles, types, products, and approval status reflect the current card library, not necessarily its state when a card was shown. Both periods' approved-card coverage uses the currently approved library.
- Last updated includes changes to a card record, such as approval or status changes. It doesn't always mean that the guidance text was edited.

#### Common issues and guidance

| What you see | What to do |
|---|---|
| Insights isn't available, or a permission message appears. | Ask your administrator to check read access to seller guidance insights and cue cards. If a retry action is available, try it again. |
| **Couldn't load insights** appears. | Select **Try again**. A failed load doesn't mean there was no guidance activity. |
| No insights are available for the period. | Check again after guidance activity has been recorded. |
| No cards match the selected filters. | Broaden or remove a filter, or select **Clear filters**. |
| **Avg. cards per guided call** is unavailable. | The report lacks complete call information or has no guided calls for the calculation. A comparison can be unavailable even when the current average appears. |
| No seller distribution is available. | No presentations were recorded for sellers during the period. There isn't a seller population to summarize. |
| No points appear in **Quadrant**. | Check filters and omission counts below the chart. Points require current approval and a known update age. |
| No cards appear in movers or the review table. | Counts might be unchanged, or no cards meet the conditions. Check the section's message. |

Use **Tab** to move among controls and chart points, and **Enter** or **Space** to activate buttons, menus, filters, and group headings. Select **View chart data** for weekly chart values in a text table, or use the help buttons beside headings for metric definitions.