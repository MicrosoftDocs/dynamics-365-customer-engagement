---
title: Sales Development agent spending policies (preview)
description: Configure spending policies for the Sales Development agent. Learn how Copilot Credit limits apply and what happens when credits run out.
ms.date: 12/03/2026
ms.topic: how-to
author: sbmjais
ms.author: shjais
ai-usage: ai-assisted
---

# Configure spending policies for the Sales Development agent (preview)

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

The Sales Development agent consumes Copilot Credits for billable activities during its paid public preview. Use spending policies in the Microsoft 365 admin center to manage this consumption. Administrators configure policy coverage and limits. Agent managers monitor credit availability and contact their billing administrator when they need more credits.

[!INCLUDE [preview-note](~/../shared-content/shared/preview-includes/preview-note-d365.md)]

## Understand how consumption applies

The *agent manager* is the person who creates and manages a Sales Development agent instance. The agent attributes consumption to the agent manager's user identity.

Campaign-related activities accrue to the instance that performs them. Each instance's consumption counts toward both of the following limits:

- The applicable per-user limit for its agent manager, if configured.
- The shared spending policy limit.

If an agent manager has multiple instances, usage across all those instances counts toward the same applicable limits. Creating another instance or campaign doesn't provide a separate allowance.

## Prerequisites

Before you configure spending policies:

- Identify each agent manager whose instances will consume Copilot Credits.
- Review the required administrator permissions and funding prerequisites in [Set up usage-based billing for Copilot Credits](/copilot/implement/usage-based-billing-copilot-credits-setup).

The Sales Development agent can access the Dynamics 365 platform without a Dynamics 365 Sales user license assigned to the agent.

## Configure spending policy coverage

Use the Microsoft 365 admin center to configure an applicable spending policy for each agent manager. You don't need separate policy assignments for individual campaigns or instances when their agent manager already has coverage.

1. Follow [Manage AI experiences enabled by usage-based billing](/copilot/implement/usage-based-billing-manage-copilot-credits) to create or update a spending policy.
2. Ensure that the policy covers the agent managers whose instances need to consume credits.
3. Include the Sales Development agent in the policy's [selected agents and services](/copilot/implement/usage-based-billing-manage-copilot-credits#select-agents-and-services).
4. Configure the policy's limits, alerts, and billing method as described in the setup guide.

For organizations with multiple agent managers, verify coverage for each manager.

## Monitor credit availability

Agent managers receive notifications in the agent's Teams chat as they approach applicable usage limits.

If you need additional credits, contact your billing administrator. If you've reached a monthly usage limit, you can also wait until the limit resets at the start of the next month.

## Understand what happens when credits run out

When available Copilot Credits reach zero or an applicable usage limit is reached:

- New campaigns and new outreach are blocked until credits become available again.
- Campaigns already in progress continue handling replies to previously sent outreach, but don't send new outreach.

Credit exhaustion doesn't stop all campaign processing.

### Resume activities when credits become available

Campaign activities resume automatically when credits become available again, unless the agent manager explicitly paused the campaign.

If you explicitly pause a campaign, its activities remain paused until you resume it. To prevent a campaign from restarting automatically when credits become available, explicitly pause it.

## Understand billing exceptions

The following sections explain how continued activity, reporting delays, and operation outcomes affect billing.

### Billing for continued activity and delayed charges

When your available Copilot Credits reach zero, new campaigns and new outreach are blocked. Campaigns already in progress can continue handling replies to previously sent outreach. New activity performed after credits run out isn't recorded for billing.

However, charges for activity completed and recorded before credits ran out, such as emails already sent, might appear later because of a delay between recording usage and reporting it for billing. These delayed charges reflect earlier activity, not new activity performed after your credits reached zero.

### Billing for failed, canceled, retried, or duplicate operations

Agent managers are charged only for billable operations that the service confirms completed successfully at the API level. Failed attempts aren't charged. If the Sales Development agent retries an operation, only successful attempts are charged.

An operation can succeed at the API level even if it returns no results or doesn't fulfill your overall request.

### Get help with billing questions

For unexpected consumption, billing disputes, or adjustment requests:

- Contact your Microsoft account representative.
- Review your licensing details in the Microsoft 365 admin center.
- Check your Microsoft agreement for applicable billing terms.

## Related information

- [Activate Sales Development agent](activate-agent.md)
- [Create a Sales Development agent instance](create-instance.md)
- [Launch live outreach with the Sales Development agent](launch-live.md)
- [Scale the Sales Development agent across teams](scale-agent.md)