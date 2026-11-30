---
title: AI-powered seller guidance overview (preview)
description: Learn how AI-powered seller guidance provides real-time cue cards alongside calls in Dynamics 365 Sales.
ms.date: 11/30/2026
ms.update-cycle: 180-days
ms.topic: overview
ms.service: dynamics-365-sales
search.app: salescopilot-docs
ms.collection: bap-ai-copilot
author: lavanyakr01
ms.author: lavanyakr
ms.reviewer: lavanyakr
ai-usage: ai-assisted
---

# AI-powered seller guidance overview (preview)

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

AI-powered seller guidance helps sellers respond to customer objections and competitor mentions during calls. It displays real-time cue cards in a pane on the right side of the Dynamics 365 Sales call experience. Sellers can view the guidance alongside the call transcript, notes, or other call information. The guidance is grounded in your organization's playbooks, battle cards, product documents, and other knowledge sources.

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-note-d365.md)]

## Key capabilities

- **Guidance during calls:** Seller guidance monitors recorded conversations for competitor mentions and customer objections.
- **Side-by-side experience:** Cue cards appear on the right side of the call experience, so sellers can continue viewing the transcript or taking notes.
- **Competitor intelligence:** Cue cards provide positioning, a suggested talk track, and supporting points when a customer mentions a configured competitor.
- **Objection handling:** Cue cards help sellers respond to price, budget, status quo, authority, and timing objections by using an acknowledge, reframe, and redirect structure.
- **Organization-specific knowledge:** Sales managers generate cards from the knowledge sources, products, and competitors configured for their organization.
- **Review and control:** Sales managers can edit, approve, delete, or create cards before activating them for sellers.
- **Usage analytics:** Administrators can review basic reporting about the usage of different cue cards.
- **Seller controls:** Sellers can expand, pin, dismiss, and rate cards without leaving the call.

## How seller guidance works

Seller guidance uses cue cards grounded in your organization's knowledge sources, products, and competitors. A sales manager reviews and approves the cards before activating them for sellers.

During a recorded call, seller guidance monitors the conversation for competitor mentions and supported customer objections. When it detects a relevant signal, it displays an approved cue card in a pane on the right side of the Dynamics 365 Sales call experience, alongside the transcript, notes, or other call information.

The card gives the seller a suggested talk track and supporting points to use in the conversation. Competitor intelligence cards help sellers position their products against a competitor. Objection handling cards help sellers acknowledge a customer's concern, reframe it, and redirect the conversation.

Sellers can expand or pin cards to keep useful guidance at hand, or dismiss cards they no longer need. This side-by-side guidance helps sellers respond in the moment without leaving the call experience to search for information.

## Roles

| Role | Task |
|---|---|
| Administrator | [Grant a sales manager editor access to the agent](configure-seller-guidance-agent.md#grant-access-to-a-sales-manager). An administrator who also performs the sales manager's tasks can complete the configuration. |
| Administrator, Sales manager, or Sales supervisor | [Configure seller guidance](configure-seller-guidance-agent.md), manage knowledge sources, products, and competitors, review and approve cue cards, and activate the feature. |
| Salesperson, sales supervisor, or sales manager | [Use seller guidance during calls](use-seller-guidance-agent.md). |

## Considerations

- Sellers must record a call for cue cards to appear.
- Cue cards remain visible until the seller dismisses them.
- Cue cards provide a talk track and supporting points.  
- An administrator can edit or delete them at any time.
- Each configured product line must have at least one competitor before cue cards can be generated.

## Related information

- [Responsible AI FAQ about AI-powered seller guidance](faqs-seller-guidance-agent.md)
- [Set up and configure AI-powered seller guidance](configure-seller-guidance-agent.md)
- [Use AI-powered seller guidance during calls](use-seller-guidance-agent.md)
