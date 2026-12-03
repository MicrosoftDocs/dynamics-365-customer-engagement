---
title: Use governance policies
description: Learn about governance policies, a rule-based system that checks AI assistants' email responses against your organization's requirements.
author: Soumyasd27
ms.author: sdas
ms.reviewer: sdas
ms.topic: how-to 
ms.collection: bap-ai-copilot
ms.update-cycle: 180-days
ms.date: 12/02/2026
ms.custom: bap-template
---

# Use governance policies

Use governance policies to evaluate email content against your organization's requirements before sending emails. Depending on the policy settings, the system records violations, displays a warning, or prevents the email from being sent.

Governance is a capability within Quality management, which also includes evaluating customer interactions, governing outgoing communications, and capturing interaction context through screen and call recording.

Quality Evaluation Agent powers the governance capabilities. Learn more in [Overview of Quality Management](/dynamics365/contact-center/use/overview-quality-management).

> [!IMPORTANT]
> This feature is intended to help customer service managers or supervisors enhance their team's performance and improve customer satisfaction. It isn't intended to be used, and shouldn't be used, to make decisions that affect the employment of an employee or group of employees, including compensation, rewards, seniority, or other rights or entitlements. <br> 
> Customers are solely responsible for using Dynamics 365, this feature, and any associated feature or service in compliance with all applicable laws, including laws that are related to accessing individual employee analytics, and monitoring, recording, and storing communications with users. As part of this compliance, customers must adequately notify users that their communications with customer service representatives (service representatives or representatives) might be monitored, recorded, or stored. As required by applicable laws, customers must also obtain consent from users before they use this feature with them. In addition, customers are encouraged to have a mechanism in place to inform their service representatives that their communications with users might be monitored, recorded, or stored.

## Prerequisites

- You have the **CSR Manager** security role.
- [Microsoft Copilot credits](../administer/setup-pay-as-you-go.md#set-up-pay-as-you-go) are configured for your environment.
- Consent for [cross-region data movement](/power-platform/admin/geographical-availability-copilot?tabs=new) is provided, if required.
- AI agents are enabled for your Dynamics 365 environment in Power Platform admin center. Learn more in [Copilot adoption in the Power Platform](/power-platform/admin/copilot/copilot-hub).

## Enable governance policies

1. In Copilot Service workspace, go to **Service** > **Governance**. The **Governance** page appears.
1. Select **New policy** or select any of the default system policies, such as **Email Template Adherence**, **Groundedness**, or **Profanity**.
1. If you select a system policy, you can edit the given conditions, save, and publish the policy to reactivate the policy. Select **Unpublish** if you need to retain it in a draft state after editing the policy.
1. If you select **New policy**, then on the **Add a policy** dialog, configure the following settings:
    1. In the **Details** section:
        - **Policy name**: Enter a name for your policy.
        - **Description**: Enter a short description for your policy.
    1. In the **Content to check** section, provide:
        - **Content type**: The content type is **Email** by default.
        - **Written by**: Select **Customer service representatives** or **Autonomous AI**.
        - **How strictly to enforce**: Select from the following options:
            - **Flag noncompliant content**:  Silently records policy violations for auditing purposes. No warning is displayed.
            - **Warn noncompliant content**: Displays a warning when policy violations are detected, but allows the email to be sent. You can review and update the email or proceed with sending the email despite the identified violations.
            - **Block noncompliant content**: Prevents the email from being sent until the policy violations are resolved.
        - **Attached files**: Select the checkbox if you want to evaluate file attachments in addition to the email body. When you select this checkbox, the system evaluates each attachment individually and determines the policy outcome from the combined evaluation results. If you select **Block noncompliant content** and any attachment violates a policy, the system blocks the entire email from being sent. Evaluation applies only to plain-text content that can be extracted from supported file formats (.docx, .pdf, and .txt). It doesn't analyze embedded or other non-text content, such as images within documents.
    1. In the **Policy strictness** section, select from the following options:
        - **Low**: Applies minimal enforcement and might allow a greater number of potential violations to pass without being flagged.
        - **Medium**: Default setting. Applies a balanced level of enforcement.
        - **High**: Applies stricter evaluation and flags more potential violations.
        - **Very High**: Applies the most aggressive enforcement, including minor deviations from policy definitions.
        Consider using High or Very High strictness when regulatory compliance requirements are strict, sensitive business information must be closely monitored, or organizations want more conservative policy enforcement. Use Low or Medium settings when reducing false positives is a higher priority.
    1. **Conditions for content**: Add conditions to select a subset of emails that meet the conditions. If you don’t select any conditions, the system evaluates all emails in the check.
1. Save and publish.

You must review the generated prompt. To refine the policy behavior, update the prompt instructions. Each prompt generation consumes Microsoft Copilot credits.

If you're using a custom Customer Service workspace app, you might need to [add governance to the site map](#add-governance-to-the-site-map-in-a-custom-customer-service-workspace-app).

## Manage policies

You can deactivate a policy by selecting **Unpublish**, delete a policy, or run a simulation for a policy.

## Configure the policy name in multiple languages

You can configure a governance policy name in one or more languages so that the policy name appears in the configured language when the policy logs a violation.

To configure languages for a policy:

1. On the **Governance** page, select a policy.
1. On the policy page, select **Edit policy**.
1. Under **Policy name**, select **Manage language**.
1. On the **Manage language** dialog, select one or more languages from the **Language** dropdown.
1. Select **Next**.
1. In the **Language** field, for each selected language, enter the translated policy name. For example, if you select German, enter the policy name in German.
1. Save your changes.

When the policy logs a violation, the policy name appears in the configured language. The violation reasoning and violation logs continue to appear in English.

## Run a simulation

Use simulation to test how a policy evaluates sample email content.

1. On the **Governance** page, on the **Policy check** tab, select **Simulation**.
1. On the **Governance policy simulation** page, on the **Simulation setup** tab, in the **Set up policy simulation** section, configure the following settings:
    1. **Simulation name**: Provide a name.
    1. **Data source**: Select **Excel Upload** or **Organization Records**. 
        1. If you select **Organization Records**, add the conditions to select the email records to test. You can select up to 30 email records.
        1. If you select **Excel Upload**, upload your file following the Excel file requirements.
    1. **Simulation scenario**: Select the policies to apply.
1. Select **Run Simulation**.

You can view the results on the **Simulation result** tab. You can **View** or **Download** the results. When you select **View** for a policy, the **Simulation overview** page appears. You can view the details of the **Simulation Setup**, **Compliance Summary**, and **Detailed Results**. The detailed results show the email body, policy, violation status, and the violation reason. You might need to adjust policy prompts to improve results.

## View detection log

View logs on the **Policy flags/blocks log** tab on the **Governance** page. For attachment violations, the log shows which attachment triggered the violation and why. Users receive feedback when an email is blocked because of an attachment violation. You can delete or refresh the logs as needed.

## Add governance to the site map in a custom Customer Service workspace app

When you're using a customized Customer Service workspace app, the Governance option might not appear in the site map. You need to manually add the Governance entry to the site map by using the Power Apps designer.

### Prerequisites

Before you begin, verify that you have:

- Access to Power Apps with permissions to edit the app.
- Permission to edit and publish the custom Customer Service workspace app.
- Privileges to assign the required table permissions.

### Add the governance site map entry

To manually add the Governance entry, follow these steps:

1. Go to **Power Apps** > **Apps**, search for the customized app, and open it.
1. Go to **Pages** and search for **Governance**. If the entry doesn't exist, select **+ New** to create one.
1. Select **Navigation URL/Link** as the page type.
1. Enter the following details:
    - Name: **Governance**
    - URL: **/main.aspx?pagetype=control&controlName=msdyn_MscrmControls.GovernanceAgent.GovernanceAgentSettingsControl**
1. After you create the page, open the right-side panel and add the following table privileges:
    - Table: `msdyn_guardrail_rule`
    - Permission: **Write**
1. Save and publish changes.
1. Perform a hard refresh to display the new site map entry.

## Related information

[Configure governance policies](../administer/configure-governance-policies.md)  
[Responsible AI FAQ for AI agents](/dynamics365/contact-center/implement/faq-rai-ai-agents)  
[Integrate governance guardrails for email custom commands](../develop/configure-governance-email-send.md)
