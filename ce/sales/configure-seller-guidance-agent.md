---
title: Set up and configure AI-powered seller guidance (preview)
description: Configure AI-powered seller guidance, generate cue cards, review their content, and activate guidance for sellers.
ms.date: 11/17/2026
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

# Set up and configure AI-powered seller guidance (preview)

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/production-ready-preview-dynamics365.md)]

Configure AI-powered seller guidance to provide sellers with real-time coaching during calls. Work with your sales enablement team to identify the product lines and competitors to support, and add knowledge sources such as playbooks, battle cards, and product documents in Microsoft Copilot Studio.

## Prerequisites

- You have the system administrator role in Dynamics 365 Sales and Microsoft Copilot Studio.
- You have an appropriate Copilot Studio license to import solutions and publish agents.

## Open seller guidance settings

1. From lower-left corner of the Sales Hub app, select **Change Area** > **App Settings**.
2. Select **Seller Guidance** from the left navigation pane.
   When you first open seller guidance, no cue cards are available. 
   :::image type="content" source="media/seller-guidance-home.png" alt-text="Screenshot of the seller guidance home page showing no cue cards available.":::

If you're a sales manager, your admin must grant you editor access. Learn more in [Grant access to a sales manager](#grant-access-to-a-sales-manager)

## Grant access to a sales manager

To allow a sales manager to configure seller guidance, upload knowledge sources, and manage cue cards, complete the following steps as a system administrator:

1. [Open seller guidance settings](#open-seller-guidance-settings).
1. Select **Generate with AI** and then select **Edit in Copilot Studio** to open the agent in Copilot Studio.  Alternatively, you can open Copilot Studio directly and select the agent from the list of available agents.
1. In Microsoft Copilot Studio, select **Seller Guidance Knowledge Agent** from the list of agents.
1. Select **Share** to share the agent with the sales manager and grant them **Editor** access.
1. Select **Publish** to publish the agent and make it available for the sales manager to use.

The sales manager can then open the seller guidance settings and add knowledge sources, configure products and competitors, and manage cue cards. 

## Add knowledge sources for cue cards

A cue card contains a title, high-level message, talk track, and up to three key points. Seller guidance generates cards from the knowledge sources you provide for your products and competitors. Ensure that the sources are accurate, current, and relevant.

1. [Open seller guidance settings](#open-seller-guidance-settings).
1. Select **Generate with AI**.
2. In the **Knowledge** section, enter the company domain name. The agent uses this domain to understand your company, suggest products and competitors, and customize the cue cards.
3. Select **Edit in Copilot Studio** to upload and manage knowledge sources for cue card generation.

   The Seller Guidance Agent opens in Microsoft Copilot Studio.

3. In the **Knowledge** section, select **Add knowledge**, and then upload sources such as playbooks, battle cards, and product documents.
4. Select **Publish** to publish the agent.

   Publishing makes the knowledge sources available for cue card generation.

5. Return to the seller guidance settings page in Sales Hub. Wait for the uploaded sources to appear, and then select **Continue**.

## Add products and competitors

Cue cards are generated for the products and competitors you configure in this section.

1. [Open seller guidance settings](#open-seller-guidance-settings).
1. Select **Products and competitors** in the **Generate cue cards with AI** page.
1. Select **Suggest products and competitors** to get suggestions based on your knowledge sources and company domain.
1. Review the suggested products and competitors, and edit or delete them as needed.
1. Select **Continue**.
1. Select **Generate cards**.

Card generation runs in the background. You can leave the page and return after the process finishes.

> [!NOTE]
> While card generation is running, you can't update AI sources. Stop generation before updating them.

## Review and approve cue cards

When card generation finishes, the **Cue cards** page displays the generated cards.

The cards are organized as follows:

- **Competitor Intelligence** cards provide positioning against a competitor, a suggested talk track, and supporting points.
- **Objection Handling** cards provide a response to common objections by using an acknowledge, reframe, and redirect structure. Filter these cards by **Price/Budget**, **Status Quo**, **Authority**, or **Timing**.

Review and manage the cards before activation:

- Select **Edit** to change a card's title, high-level message, talk track, or key points. Editing an approved card changes its status to **Pending Review**.
- Select **Approve** to make a card eligible for sellers and protect it from regeneration. Select **Unapprove** to return it to review.
- Select **Delete** to remove a card.
- Select **Approve all** to approve all pending cards.
- Select **Add custom card** to create a card for an objection or competitor that didn't get generated automatically. Learn more in [Add a custom card](#add-a-custom-card).
- Select **Import more cards** to import cards from an external source. Learn more in [Import cue cards](#import-cue-cards).

## Add a custom card

1. [Open seller guidance settings](#open-seller-guidance-settings).
1. Select **Add custom card**.
2. Select **Competitor Intelligence** or **Objection Handling** as the card type.
3. If you selected **Objection Handling**, select **Price/Budget**, **Status Quo**, **Authority**, or **Timing** as the objection type.
4. Enter a title, high-level message, talk track, up to three key points, and an optional source link.

   The **Live preview** pane shows how the card appears to sellers as you enter its content.

   :::image type="content" source="media/add-custom-cue-card-live-preview.png" alt-text="Screenshot of the Add custom cue card dialog with card fields on the left and a Live preview of the Competitor Intelligence card on the right.":::

5. Save the card.

## Import cue cards

You can manually create cue cards in a JSON file and import them into the system. The JSON file should follow the structure required for cue cards, including fields for the card type, title, high-level message, talk track, key points, and optional source link. You can download the template by using the following steps, update it, and then import it back into the system.

1. [Open seller guidance settings](#open-seller-guidance-settings).
1. Select **Import cue cards**.
   :::image type="content" source="media/seller-guidance-import-cards.png" alt-text="Screenshot of the Import cue cards dialog.":::
1. Select **Download template** to download the JSON template for cue cards.
1. Fill in the template with your cue card information.
1. Return to the **Import cue cards** dialog and select **Browse files** to locate and upload your completed JSON file.

## Activate seller guidance

Select **Start** on the Seller Guidance page to activate seller guidance. Sellers can receive cue cards for the configured product lines starting with their next recorded call.

## Related information

- [AI-powered seller guidance overview](seller-guidance-agent.md)
- [Use AI-powered seller guidance during calls](use-seller-guidance-agent.md)
