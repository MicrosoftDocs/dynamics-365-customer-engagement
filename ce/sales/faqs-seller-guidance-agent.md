---
title: Responsible AI FAQ about AI-powered seller guidance (preview)
description: Learn about the capabilities, intended use, limitations, and responsible use of AI-powered seller guidance in Dynamics 365 Sales.
ms.date: 11/30/2026
ms.update-cycle: 180-days
ms.topic: faq
ms.service: dynamics-365-sales
ms.custom: bap-template
author: lavanyakr01
ms.author: lavanyakr
ms.reviewer: lavanyakr
search.app: salescopilot-docs
ms.collection: bap-ai-copilot
ai-usage: ai-generated
---

# Responsible AI FAQ about AI-powered seller guidance (preview)

These frequently asked questions help you understand the capabilities, intended use, limitations, and responsible use of AI-powered seller guidance in Dynamics 365 Sales.

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-note-d365.md)]

## What is AI-powered seller guidance?

AI-powered seller guidance helps sellers respond to customer objections and competitor mentions during recorded calls. It displays relevant cue cards alongside the call transcript, notes, or other call information in Dynamics 365 Sales.

The guidance is grounded in your organization's knowledge sources, such as playbooks, battle cards, and product documents. A sales manager or administrator reviews and approves the cue cards before activating them for sellers.

## What are the capabilities of seller guidance?

Seller guidance supports the following capabilities:

- **Cue card generation:** Generates suggested talk tracks and supporting points from configured knowledge sources, products, and competitors.
- **Competitor intelligence:** Displays approved cards to help sellers position products when a customer mentions a configured competitor.
- **Objection handling:** Displays approved cards for price, budget, status quo, authority, and timing objections. These cards use an acknowledge, reframe, and redirect structure.
- **Human review and control:** Lets sales managers and administrators edit, approve, delete, or create cue cards before making them available to sellers.
- **In-call controls:** Lets sellers expand, pin, dismiss, and rate cards while continuing the conversation.

For more information, see [AI-powered seller guidance overview](seller-guidance-agent.md).

## What is the intended use of seller guidance?

Seller guidance is intended to support sellers during customer conversations by making organization-specific guidance available when it's relevant. Use it to help sellers find approved messaging without leaving the call experience.

The feature supports, rather than replaces, the seller's judgment. Review the suggested talk track and adapt it to the customer's question and the conversation. Don't treat a cue card as a guarantee that a statement is accurate, current, or appropriate for every customer.

## What data does seller guidance use?

During setup, seller guidance uses the company domain, knowledge sources, products, and competitors that you configure for your organization to suggest products and competitors and generate cue cards.  

During a recorded call, it monitors the conversation for competitor mentions and supported customer objections to display relevant approved cards.

Only provide knowledge sources that your organization authorizes for this purpose. Review source documents and generated cards for sensitive information before making the guidance available to sellers.

## How can I evaluate seller guidance? What metrics can I use to measure performance?

Before deploying seller guidance broadly, validate the generated cards and in-call experience against your organization's approved sales content and representative call scenarios.

Consider the following quality measures for your validation:

- **Groundedness:** Check whether the claims in a cue card are supported by the configured knowledge sources.
- **Accuracy and currency:** Verify product details, competitor comparisons, and suggested responses against current approved information.
- **Relevance:** Check whether cards match the competitor or objection discussed in the call.
- **Coverage:** Identify supported competitor mentions and objections for which a relevant card doesn't appear.
- **Appropriateness:** Review talk tracks for misleading claims, biased language, or responses that don't fit the customer's concern.

The **Insights** page provides cue card usage reporting, such as seller reach and card presentations. Usage metrics show how often guidance appears, but don't establish its factual accuracy or appropriateness. For more information, see [View cue card analytics](seller-guidance-cue-card-analytics.md).

## What are the limitations of seller guidance, and how can I minimize their impact?

- **Guidance depends on source quality.** Incomplete, inaccurate, or outdated sources can lead to incomplete or inaccurate cards. Maintain current, relevant knowledge sources, and verify generated content before approval.
- **Coverage depends on configuration.** Guidance is based on configured products, competitors, and supported objection types. Review the configuration for your sales scenarios, and add custom cards where appropriate.
- **AI can misinterpret context.** A card might not fit the customer's meaning or the stage of the conversation. Sellers should assess its relevance and dismiss guidance that doesn't apply.
- **Calls must be recorded.** Cue cards don't appear unless the call is recorded. Follow your organization's recording, consent, and privacy requirements.
- **Approval isn't a substitute for ongoing review.** Product information and competitor positioning can change after a card is approved. Periodically review approved cards and update or remove outdated guidance.

## What operational factors and settings allow for effective and responsible use?

Sales managers and administrators can configure the knowledge sources, products, competitors, and cue cards to match their organization's needs.

To support responsible use:

1. Grant the people responsible for configuration the appropriate access to the agent in Microsoft Copilot Studio.
2. Provide accurate, authorized knowledge sources, and publish the agent after updating its knowledge.
3. Review suggested products and competitors before generating cards.
4. Review each card for accuracy, appropriate language, and alignment with your organization's policies before approving it.
5. Activate seller guidance only after reviewing the cards you intend sellers to use.
6. Monitor usage and collect seller feedback to identify guidance that needs review.

While card generation is running, you can't update AI sources. Stop generation before updating them. Refreshing generated cards preserves previously approved cards, so review approved content separately when source information changes.

For more information, see [Set up and configure AI-powered seller guidance](configure-seller-guidance-agent.md).

## How can sellers provide feedback?

During a call, sellers can select **Thumbs up** when a card is useful or **Thumbs down** when it isn't useful. Select the same icon again to remove the rating.

Sellers should also report incorrect or outdated guidance to the sales manager or administrator responsible for the cards so that the content can be reviewed and corrected.

For more information, see [Use AI-powered seller guidance during calls](use-seller-guidance-agent.md).

## Related information

- [AI-powered seller guidance overview](seller-guidance-agent.md)
- [Set up and configure AI-powered seller guidance](configure-seller-guidance-agent.md)
- [Use AI-powered seller guidance during calls](use-seller-guidance-agent.md)
- [Responsible AI FAQs for Dynamics 365 Sales](responsible-ai-overview.md)
