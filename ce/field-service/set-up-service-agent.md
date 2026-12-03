---
title: Set up Service Agent for Field Service (preview)
description: Complete customer setup after preview enablement, assign users, configure Copilot, and test Field Service scenarios.
ms.date: 12/02/2026
ms.topic: how-to
ms.service: dynamics-365-field-service
author: jasonccohen
ms.author: jacoh
ms.reviewer: puneetsingh
ms.collection: bap-ai-copilot
ai-usage: ai-generated
---

# Set up Service Agent for Field Service (preview)

[!INCLUDE [public-preview-banner](../includes/public-preview-banner.md)]

After Microsoft confirms preview enablement for your Dynamics 365 environment, your administrators can complete the setup below. Environment enablement, app assignment, and user permissions are separate steps.

If you haven't enrolled, learn more in [Request public preview access](service-agent-preview.md). Submitting the form doesn't immediately enable an environment.

[!INCLUDE [service-agent-preview-note](includes/service-agent-preview-note.md)]

## Before you begin

- Confirm the environment name and URL in your Microsoft enablement email. Complete the steps for that environment.
- Involve a Microsoft 365 administrator for Service app assignment, a Power Platform or Dynamics 365 administrator for environment settings and security, and a maker authorized to publish the apps.
- Confirm that participants meet the applicable licensing requirements and have the appropriate security roles for Dynamics 365 Field Service. Learn more about licensing terms in [Microsoft Product Terms](https://www.microsoft.com/licensing/terms/).
- Identify a small group for initial testing and representative records to use. Check your workflows, customizations, integrations, and permissions before expanding access.

Learn more about technical prerequisites in [Add Microsoft Copilot for app users in model-driven apps](/power-apps/maker/model-driven-apps/add-microsoft-365-copilot#prerequisites).

## Confirm the Field Service update

The preview setup requires Field Service **8.8.152 or later** in the enabled environment. Check the installed version under **Dynamics 365 apps** in the Power Platform admin center.

Before updating, review pending changes to the **Field Service** and **Field Service Mobile** model-driven apps. Publish only the changes you intend to release, or discard unwanted edits. The preview update can publish the apps, including pending edits.

Follow the update path in your enablement email. If an update is available, follow [Update apps and solutions](update-field-service.md). If the required version isn't offered, reply to the enablement email so Microsoft can confirm the supported update path. Don't assume another environment is enabled because it has the same version.

## Make the Service app available

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com/).
2. Go to **Agents** > **All agents** > **Registry** and locate **Service**, published by **Microsoft Corporation**.
3. If it isn't installed, install [Service from Microsoft Marketplace](https://marketplace.microsoft.com/product/WA200006602). Review the requested permissions and deployment scope.
4. Open **Users** and choose the appropriate assignment below.

### All eligible users

1. Set **Installed to**, sometimes labeled **Installed for**, to **Entire organization**.
2. Set **Available to** to **All users**.
3. Select **Update**.

### Selected users or groups

1. Create or identify a Microsoft Entra group containing the intended participants, or select individual users.
2. Set **Installed to** or **Installed for** to **Specific users or groups** and select those participants.
3. Set **Available to** to **Specific users or groups** and select the same participants.
4. Review existing installations, organization-wide assignments, and overlapping group membership.
5. Select **Update**, then test access with an included user and an excluded user.

Installation and availability are separate controls. Changing **Available to** alone doesn't necessarily narrow a broader deployment.

These settings govern the shared **Service** app, including Customer Service capabilities. Coordinate assignment changes with other service owners. App assignment doesn't grant Dynamics 365 environment access, record permissions, or access to every Copilot client. Verify access separately in each intended experience.

Learn more about administration requirements and deployment in [Manage the Service app](../customer-service/use/manage-service-app.md).

## Enable Copilot for the environment and apps

1. Have your Microsoft 365 administrator enable the tenant setting that allows Dataverse business data in Microsoft Copilot for the intended users. The current setting can appear as **Business Applications data in Work IQ available to Copilot**. Follow [Microsoft 365 admin center Copilot Dataverse settings](/power-apps/maker/data-platform/data-platform-intelligence#enable-microsoft-365-admin-center-copilot-dataverse-settings).
2. Set **Dataverse search** to **Default** or **On** for the environment. Learn more in [Configure Dataverse search](/power-platform/admin/configure-relevance-search-organization).
3. In the Power Platform admin center, go to **Copilot** > **Settings**. Under **Power Apps**, expand **Chat Agent** and select **Microsoft Copilot**.
4. Select the enabled environment, choose **Edit Setting**, set the option to **On**, and select **Save**.
5. In [Power Apps](https://make.powerapps.com/), select the same environment and open the **Field Service** model-driven app for editing.
6. Select **Settings** > **Features**, turn on **Microsoft Copilot in model-driven apps**, save, and publish the app.
7. Repeat the app setting for **Field Service Mobile** where that experience is included in your preview enablement, then refresh or reopen the apps.

Follow the current prerequisites in [Add Microsoft Copilot for app users in model-driven apps](/power-apps/maker/model-driven-apps/add-microsoft-365-copilot), including any additional Dataverse data-availability settings applicable to your experience. Enabling an app setting doesn't establish support for every mobile client or offline operation.

## Check user permissions and technician resources

Use each participant's regular account to check access. Service Agent uses the signed-in user's existing Dataverse permissions. Installing the Service app doesn't grant additional access to business records or actions.

**Technicians using personal-schedule requests:** Link the Dynamics 365 user to exactly one active bookable resource of type **User**. Requests such as "my schedule" and "my next job" can use this resource to identify the technician's work. Learn more in [Set up bookable resources](set-up-bookable-resources.md).

**Dispatchers, service managers, and other users:** A personal resource link isn't required for every tool. Where supported, name the resource explicitly, such as "Plan Jordan Reyes's day tomorrow." The user still needs permission to read the resource and related records.

For custom technician roles that use work-progress plans, include permission to create, read, update, delete, append, and append to Field Service agent change-plan records, with access levels appropriate to the workflow. Permissions for the underlying work orders, bookings, tasks, parts, and notes are also required. Learn more in [Capture work progress](../developer/reference/mcp-tools/capture_work_progress.md).

App-level Copilot settings aren't a separate Field Service-only per-user access switch. Check both app assignment and Dynamics 365 security, including the behavior for an excluded user in each intended experience. Learn more in [Set up users and security roles](users-licenses-permissions.md).

## Test before expanding access

1. Open Copilot in the enabled Field Service environment and confirm that Service Agent is available and connected to the expected environment.
2. Start with a read-only request, such as "What's on my schedule today?" For a dispatcher or manager, name a resource explicitly.
3. Open a test work order and ask "Show the service tasks on this work order."
4. Describe completed work on test records. Review the proposed changes, then follow the confirmation steps before applying them. Check the resulting records.
5. Where Field Service Mobile is included in your enablement, repeat the access and initial read-only checks there.

Complete any tool-execution confirmation your app presents. Retrieving information, preparing changes, and saving updates are distinct operations; confirmation behavior can differ by tool and experience. For example, preparing work progress stores a temporary plan for review without applying its proposed changes to job records.

Start with a small group, monitor outcomes, and expand only after your organization has reviewed the results and applicable preview terms. Validate custom business rules and integrations rather than assuming app-only behavior is reproduced by every agent action.

Administrators should also define retention and cleanup for expired work-progress change plans under the organization's data policy. Verify the record selection before scheduling deletion so active plans aren't removed.

## If setup doesn't work

| What you see | What to check |
|---|---|
| The required Field Service update isn't available. | Reply to the Microsoft enablement email to confirm the supported update path. |
| Service Agent is missing. | Check environment enablement, Service app installation and both assignment scopes, Copilot settings, and app publication. |
| "My schedule" can't identify a technician. | Check the user's active User-type bookable-resource link and access to bookings. |
| A user can read records but can't review or apply work progress. | Check change-plan access and the business-record privileges needed for the proposed updates. |
| An excluded user still has access. | Review existing installations, organization-wide assignments, group membership, and access in each intended client. |

If you're still blocked, reply to your Microsoft enablement email with the environment URL, the step or request attempted, and the error or unexpected result. Don't include passwords, tokens, or sensitive customer data. A preview escalation doesn't establish a support response-time commitment.

## Next steps

- [Field Service capabilities in Service Agent](service-agent-overview.md).
- [How MCP tools support Field Service scenarios](service-agent-mcp-tools-overview.md).
- [Configure supported layouts and extensions](configure-service-agent.md).

[!INCLUDE[footer-include](../includes/footer-banner.md)]
