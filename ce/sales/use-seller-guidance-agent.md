---
title: Use AI-powered seller guidance during calls (preview)
description: Use real-time cue cards alongside calls to respond to objections and competitor mentions in Dynamics 365 Sales.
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

# Use AI-powered seller guidance during calls (preview)

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/production-ready-preview-dynamics365.md)]

AI-powered seller guidance helps you respond to customer objections and competitor mentions without interrupting the flow of a call. Relevant cue cards appear in a pane on the right side of the Dynamics 365 Sales call experience. You can view the cards while continuing to read the transcript, take notes, or use other call features.

## Prerequisites

- Your sales manager or administrator configured and activated seller guidance.
- You have the salesperson, sales supervisor, or sales manager role.

## Get guidance during a call

1. In Sales Hub, call a contact.
2. When the call connects, record the conversation.

   > [!IMPORTANT]
   > You must record the call for cue cards to appear.

3. Continue the conversation. Cue cards appear automatically in the seller guidance pane on the right side of the call experience.

Seller guidance monitors the conversation for configured competitor names and customer signals that indicate price, budget, status quo, authority, or timing objections. When it detects a supported signal, it displays a cue card with a suggested talk track and supporting points.

## Respond to a competitor mention

When a customer mentions a configured competitor, a **Competitor Intelligence** cue card appears in the seller guidance pane based on the competitor's name and the discussions context.

1. Review the suggested talk track, and adapt it to the conversation.
2. Select **Show more** to view the supporting points.
3. Select **Show less** to collapse the card or **Dismiss** to remove it from the pane.

## Respond to an objection

When seller guidance detects a supported objection, an **Objection Handling** cue card appears. The talk track uses an acknowledge, reframe, and redirect structure to help move the conversation forward.

1. Review the suggested talk track, and adapt it to the conversation.
2. Select **Show more** to view the supporting points.
3. Select **Show less** to collapse the card or **Dismiss** to remove it from the pane.

If seller guidance detects more signals, new cards appear above earlier cards. Cards remain visible until you dismiss them.

## Pin or dismiss a card

1. Select the **Pin** icon on a cue card to keep it at the top of the seller guidance pane as new cards appear.
2. Select the **Pin** icon again to unpin the card.
3. Dismiss a card when you no longer need it.

## Rate a card

1. Select **Thumbs up** when the guidance is useful, or select **Thumbs down** when it isn't useful.
2. To remove your rating, select the same icon again.

## Related information

- [AI-powered seller guidance overview](seller-guidance-agent.md)
- [Set up and configure AI-powered seller guidance](configure-seller-guidance-agent.md)
