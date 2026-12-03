---
title: Request Service Agent public preview access for Field Service
description: Request gated public preview access to Field Service capabilities in Service Agent for selected Dynamics 365 environments.
ms.date: 12/02/2026
ms.topic: how-to
author: jasonccohen
ms.author: jacoh
ms.reviewer: puneetsingh
ms.collection: bap-ai-copilot
ai-usage: ai-generated
---

# Request Service Agent public preview access for Field Service

[!INCLUDE [public-preview-banner](../includes/public-preview-banner.md)]

Request access to try Field Service capabilities in Service Agent through the gated public preview. Enroll each Dynamics 365 environment where you want to use the capabilities. Your organization manages individual users and their permissions separately.

[!INCLUDE [service-agent-preview-note](includes/service-agent-preview-note.md)]

## Before you begin

Work with your administrator to identify the environments you want to enroll and collect their **Organization IDs**.

Use the **Organization ID**, not the separate **Environment ID**, for each environment.

## Find the Organization IDs

For each environment:

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/).
2. Select **Manage** > **Environments**.
3. Open the environment.
4. In **Details**, copy **Organization ID**.

For more information, see [Find environment and organization IDs](/power-platform/admin/determine-org-id-name).

## Request preview access

1. Open the [Service agent enablement for Field Service scenarios: Gated public preview opt-in form](https://aka.ms/fsagentpreview).
2. Enter your name, work email address, and company or organization name.
3. Enter the **Organization IDs for the Dynamics 365 environments you want to enroll**. Separate multiple Organization IDs with commas.
4. Select **I would like to opt in**.
5. Complete any optional sections you want to share, and submit the form. Usage information, technical details, and interest in working more closely with Microsoft are optional.

Don't include passwords, secrets, customer records, or other sensitive information in your responses.

## After you submit the form

Submitting the form doesn't immediately enable access. Microsoft confirms enablement separately for the environments you submit.

Microsoft will email the work address you provided when your submitted environments are enabled. Then [complete customer setup](set-up-service-agent.md), including the Field Service update, Service app assignment, Copilot settings, and user permissions. Environment enablement alone doesn't complete those steps.

If you express interest in working more closely with Microsoft, you might be contacted separately about preview discussions, research, or feedback. Contact isn't guaranteed and isn't required for preview enrollment.

## Next steps

- [Set up Service Agent after environment enablement](set-up-service-agent.md).
- [Field Service capabilities in Service Agent](service-agent-overview.md).
- [How MCP tools support Field Service scenarios](service-agent-mcp-tools-overview.md).
- [Configure Service Agent capabilities for Field Service](configure-service-agent.md).

[!INCLUDE[footer-include](../includes/footer-banner.md)]
