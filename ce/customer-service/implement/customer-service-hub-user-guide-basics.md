---
title: Learn the basics of the Customer Service Hub app
description: Learn the basics of Customer Service Hub in Dynamics 365 Customer Service, including its removal for new Enterprise organizations and how to migrate to Copilot Service workspace.
ms.date: 11/30/2026
ms.topic: concept-article
author: lalexms
ms.author: laalexan
ms.reviewer: laalexan
---

# Learn the basics of Customer Service Hub

> [!IMPORTANT]
> Microsoft is removing Customer Service Hub. As of February 2025, new organizations with Enterprise licenses can't access the Customer Service Hub app, and the app is hidden in these environments. Copilot Service workspace is the default for the Customer Service representative profile. Microsoft continues to support Customer Service Hub for existing organizations and for new customers with license types other than Enterprise, such as Customer Service Professional. Microsoft recommends that all customers migrate to Copilot Service workspace. Learn more in [Customer Service Hub app removal and migration FAQ](../administer/faq-csh-removal.md) and [Customer Service Hub app is removed for new organizations with Enterprise licenses](deprecations-customer-service.md#customer-service-hub-app-is-removed-for-new-organizations-with-enterprise-licenses).

This article describes the basic features of Customer Service Hub for organizations that still use the app.

## Migrate to Copilot Service workspace

Copilot Service workspace is a multisession app where representatives can work on multiple cases and conversations at a time in a single workspace. To move from Customer Service Hub to Copilot Service workspace:

1. Review the features of Copilot Service workspace in [Get started with Copilot Service workspace](csw-overview.md).
1. Configure Copilot Service workspace to include the customizations you use in Customer Service Hub. Learn more in [Migrate to Copilot Service workspace from Customer Service Hub](../administer/migrate-to-csw.md#migrate-to-copilot-service-workspace-from-customer-service-hub).
1. Help your representatives get familiar with the new app by using [Copilot Service workspace in a day](https://go.microsoft.com/fwlink/?linkid=2300097).

If you're an existing Enterprise customer and your business still requires Customer Service Hub, follow the steps to enable it in [I'm an existing enterprise customer and still need to use Customer Service Hub. How do I enable it?](../administer/faq-csh-removal.md#im-an-existing-enterprise-customer-and-still-need-to-use-customer-service-hub-how-do-i-enable-it). If the app doesn't appear in your app list, go to [Why doesn't Customer Service Hub appear in my app list?](../administer/faq-csh-removal.md#why-doesnt-customer-service-hub-appear-in-my-app-list).

## Open Customer Service Hub

> [!NOTE]
> The options in this section are available only to users with the Customer Service app access role, System Administrator role, or System Customizer role.

Use the Customer Service Hub app on a desktop browser or mobile device to manage knowledge articles and cases. Open Customer Service Hub in one of the following ways:

**Desktop browser**

- On the Dynamics 365 page, in the **Published Apps** area, select **Customer Service Hub**.

  ![Navigate to the application settings for Customer Service Hub.](../media/open-csh.png "Open the Customer Service Hub")

- If you're on the Settings page, in the Dynamics 365 Customer Service site map, go to the app switcher, and then select **Customer Service Hub**.

  ![Open the Customer Service Hub site map.](../media/open-csh-sitemap.png "Customer Service Hub site map")

**Mobile device**

To access the Customer Service Hub app on a mobile device:

1. Install the Dynamics 365 Customer Service mobile app. Learn more in [Install Dynamics 365 for phones and tablets apps](../../mobile-app/install-dynamics-365-for-phones-and-tablets.md).

1. From the My Apps page, select **Customer Service Hub**.

   ![Select Customer Service Hub on a mobile device.](../media/ChooseAnApp_1.png "Customer Service Hub on mobile")

## Work with case management record types, dashboards, and tools

In the Customer Service Hub app, you can find everything you need to manage customer service for your organization:

- Dashboards
- Activities: Email, Task, Appointment, Phone Call, Social Activity
- Accounts
- Contacts
- Social Profiles
- Cases
- Queues
- Knowledge Articles

The Customer Service Hub app comes with a site map that makes it easy to move around the app. Learn more in [Understand the site map navigation](#understand-the-site-map-navigation).

## Understand the site map navigation

Here's what each record type in the site map is used for:

- **Dashboards** collect all your most important data in one place. You can select from multiple dashboards based on your role.
- **Activities** help you keep track of tasks, email messages, appointments, phone calls, and more.
- **Accounts** are the companies you do business with.
- **Contacts** help you manage and store information about the customers you work with.
- **Social Profiles** let you track a contact's presence in social media.
- **Cases** help you create and track your customer requests and issues.
- **Queues** keep track of cases waiting for you to work on.
- **Knowledge Articles** capture your customers' questions, issues, feedback, and resolutions, so that other representatives can benefit from them.

To use the site map:

1. Select the site map icon ![Site map icon.](../media/sitemap-icon.png "Site map"), select **Service**, and then select a record type.

   ![Navigate records.](../media/v9-navigate-records.png "Navigate Records")

   When you select a record type from the menu, such as Accounts, Contacts, or Cases, a list (also known as a grid) appears with the corresponding customer records.

   To view recently opened records, select the down arrow next to the record type in the site map.

1. Select **...** to go to **Training**, and access the documentation site to view the **Help Center**.

1. You can also access **Service Management** from the site map. Select **...** to go to **Service Management**.

   [!INCLUDE[csh-deprecation](../../includes/csh-deprecation.md)]

1. Select **Favorites and Recent** ![Recent button.](../media/fav-and-recent.png) to get a list of recently viewed records, or to review pinned favorites.

   For a mobile device, the site map appears as illustrated in the following image:

   ![mobile-site map.](../media/mobile-sitemap.png "Customer Service Hub site map on mobile")

## Open the default dashboard for a record type

When you're viewing the list of records for a specific record type, select **Open Dashboards** in the command bar to switch to the default dashboard for that record type.

To return to the list of records, select **Open Views** in the command bar.

Learn more in [Manage cases using interactive dashboards](../use/customer-service-hub-user-guide-dashboard.md).

## Navigate through records and pages

When you're viewing a record:

1. Select and expand **Open Record Set** to go to other records.

    ![Open record set behavior in top nav.](../../channel-integration-framework/media/Nav-fly-out-1.png "Open record set in top nav")

1. A side panel opens where you can view other records. Select a record in the panel to view its details.

    ![Record set list.](../../channel-integration-framework/media/Nav-fly-out-2.png "Record set list")

> [!NOTE]
> The **Open Record Set** option isn't available on devices with smaller screens.

## Quickly create new records

To create records quickly by filling in only the most basic information, select **New** ![Create button.](../media/quick-create-button.png "Create button") on the nav bar.

> [!TIP]
> On a mobile device, from the nav bar, tap ![Tap the ellipsis.](../media/ellipsis.png "Tap the ellipsis") and then tap **Quick Create Menu**.

## Email a link

You can email links to records so your colleagues can quickly find these records by selecting the links. To email links to records, select one or more records in the list, and then on the command bar, select **Email a link**. The default email client opens with the links to these records. The recipients can view all content in the records for which they have permission.

## Know your forms

Forms are designed to help you quickly handle important customer service tasks and complete actions from a single place.

The following sections describe the different components of a form.

### Business processes

In Customer Service Hub, forms for cases and knowledge articles include a process bar (also called a business process flow), which appears when you save the record for the first time.

When you select a process stage on the process bar, the system shows the steps to take to complete that stage. A flag on a stage indicates the stage you're currently on. When you select an active stage, the **Next Stage** button moves to the next stage in the process.

The stages in the business process flow are displayed in floating mode or docked mode. Stages can be aligned in a vertical layout, instead of horizontal, which makes it easier to review the required steps to move forward. You can also choose to include an optional step in the business process flow and define criteria to trigger it.

![Business process flows.](../media/business-process-flow.png "Business process flows")

If there's more than one process to follow, you can switch between them by selecting **Process** > **Switch Process** on the command bar, and then selecting the process you want to use. Or you can choose to abandon the process if it no longer applies.

When a business process flow based on multiple tables is applied to a case or a knowledge article, the following limitations apply:

- The business process flow based on multiple tables isn't displayed on the form.
- The **Switch Process** option only shows business process flows that are based on a single table.
- If there are only multitable business process flows for a table, the **Switch Process** option isn't available.

### Tabs on the form

Each case form is composed of one or more tabs. By default, the **Summary** tab shows information about the customer, interactions with the customer, and other related records. You can select different tabs to enter or review other details of a record.

For example, here's how the tabs appear on the case form:

![Case form tabs.](../media/v9-case-form-tabs.png "Case form tabs")

This table lists the default tabs for each record type and the information that they show for a particular record.

|Record type|Default tabs|
|-----------------|------------------|
|Case|**Summary**. Includes the customer card, Timeline, and the Related section.<br />**Details**. Tracks Case details, other details, and social response details of the case.<br />**Case Relationships**. Shows merged cases, child cases, and associated knowledge articles. You can add a child case to the current case from the Child Cases list. It also shows a list of knowledge articles associated with the case.<br />**SLA**. Shows the related SLA KPI Instance records that are created for each SLA KPI that is tracked for the case.<br />**Related**. Shows related tables, such as activities and connections.|
|Account|**Summary**. Includes the customer card, Timeline, and the Related section.<br />**Details**. Tracks other details like company profile, marketing details, contact preferences, and billing and shipping.<br />**Related**. Shows related common tables.|
|Contact|**Summary**. Includes the customer card, Timeline, and the Related section.<br />**Details**. Tracks other details like personal information, marketing details, contact preferences, and billing and shipping.<br />**Related**. Shows related common tables.|
|Activities|Activity forms show a tab called Task for the respective activity and a Related tab for common tables.|
|Knowledge Articles|**Content**. Lets you write and edit the content for the article.<br />**Summary**. Tracks basic settings, Timeline, publishing settings, and related information.<br />**Analytics**. Shows the number of views, feedback, and a list of cases using the article.<br />**Related**. Shows related common tables.|
|Social Profiles|**Social Profile**. Captures general information, and social profile details along with related social profiles.<br />**Related**. Shows related common tables.|

### Contact card

The contact card displays a complete view of your customer's touch points. This card is available in the **General Information** section of the **Summary** tab.

![Contact card.](../media/contact-card.png "Contact card")

You can add a picture to the account or contact record in Dataverse, and it appears on this card. You can make calls to customers from the contact card using Skype for Business – IP telephony.

For account records, the card shows contact details for the primary contact associated with the account. For contact records, the card appears if the contact is the customer value on the case form.

### Related section

In the **Related** section (also known as the reference panel), use the tabs to review related records for the current record. This section is enabled by default for account, contact, case, and knowledge article records. Your customizer can add this section for all tables (including custom tables) that are enabled for the interactive experience. The reference panel is also available in model-driven apps. Learn more in [Reference panel in model-driven apps](/powerapps/user/navigation#reference-panel).

By default, the first tab in the Related section of a case record shows the **Recent Cases and Entitlements** for the current case record you're working on.

![Reference panel.](../media/reference-panel.png "Reference panel")

The second tab in the Related section of a case record is the **Knowledge Base search**. Knowledge Base search lets you search for the knowledge articles related to a specific record. It also lets you view automatic suggestions. You can filter the search results to display articles that are Published, Draft, or Approved. Learn more in [Search knowledge articles](../use/search-knowledge-articles-csh.md).

The third tab in the Related section of a case record displays **Similar Cases**. Select **...** on a record to follow or unfollow the case, and explore other options.

![Similar cases.](../media/similar-cases.png "Similar cases in Reference panel")

Watch this video to learn more about the reference panel in Customer Service Hub:

> [!VIDEO 582704c0-0a8d-4a6c-a89b-2fa86cfa4e3b]

> [!NOTE]
> You can configure rules that help you view similar cases based on automatic suggestions. Learn more in [Use advanced similarity rules to view similar case suggestions](../administer/suggest-similar-cases-for-a-case.md).

Similarly:

- For **Accounts** records, you can view **Contacts**, **Recent Opportunities**, **Recent Cases**, and **Entitlements** in the Related section.
- For **Contacts** records, the Related section displays **Recent Opportunities**, **Recent Cases**, and **Entitlements**.
- For **Knowledge articles** records, select an article and go to the **Summary** tab to view the **Related Information** panel. Here you can view **Related versions**, **Related translations**, **Related categories**, **Related articles**, and **Related products** for an article.

> [!NOTE]
> Your system administrator or customizer can choose whether to include the Related section in a form. They can also decide what related data to display in the section for each form.

#### Reference panel reflow

Customer Service Hub is available on a desktop browser and on a mobile device. Depending on the zoom level and the resolution of the system on which you're accessing the app, the reference panel adjusts the tabs and records for an optimum experience.

For example, on a browser, if you zoom in to about 100% or more, the tabs get docked on the top of the panel.

![Reference panel zoomed in.](../media/rp-zoomin.png "Reference panel reflow")

Similarly, if you zoom out to about 60-70%, the records appear in grid form.

![Reference panel zoomed out.](../media/rp-grid-zoomout.png "Reference panel reflow")

## Understand activities

Activities are the tasks that you or your team perform while interacting with customers. An activity is any action that can be entered on a calendar and has time dimensions (start time, stop time, due date, and duration) that help determine when the action occurred or is planned to occur.

For example, you can make a record to track a phone call with a customer, or list an appointment scheduled with a customer to discuss a certain issue. You can create activities for yourself, or assign them to other representatives.

Dynamics 365 Customer Service supports the following activities:

- Email
- Task
- Appointment
- Phone Call
- Social Activity

> [!NOTE]
> You can create and edit emails in the Customer Service Hub app on a desktop browser. However, on a mobile device, email is read-only in the app.

### Open Activities view

In the Customer Service Hub site map, select **Service** > **Activities**. The **My Activities** view appears.

![Activities view.](../media/activities-csh-email.png "Activities view")

- Select ![Quick create activity.](../media/quick-create-button.png) in the nav bar to go to **Activities** to quickly add a new activity.

- Select **My Activities** to switch between activity views.

- Select **Due** to review the list of activities that are coming due or are already overdue.

- Explore the command bar options to create a new activity, such as a **Task**, **Email**, **Appointment**, or **Phone call**.

  For example, to create a new email, select **Email** from the command bar. The **New Email activity** form appears.

- Select **...** in the command bar and go to **Open Dashboards** to open the activity dashboard.

- To view the status of an activity, select the activity record. The status appears in the bottom-left corner of the activity form.

### Insert a knowledge article into an email

While working on an email, you can quickly help customers by searching and selecting a relevant knowledge article to include in your email. You can insert the article, share a link to it, or both, in the body of your message.

1. On an email form where you're drafting, place your cursor where you want to place the knowledge article or its link, and then select **Insert Knowledge Article**.

   The **Select knowledge article to insert** page appears.

   > [!div class="mx-imgBorder"]
   > ![Select knowledge article to insert.](../media/email-insert-knowledge-article.png "Select knowledge article to insert page")

1. Search for the article you want to include. Learn more in [Search knowledge articles](../use/search-knowledge-articles-csh.md).

   A list of available articles appears. You can select an article in the search results to view it in the preview pane.

1. When you find the article you want to include, take one of the following actions:

   - To insert an article into the email, select the **Insert content** icon for the article in the search results, or select **Insert article content** at the top of the article preview pane. This action inserts the content into the body of your email and closes the **Select knowledge article to insert** page.

     > [!div class="mx-imgBorder"]
     > ![Insert content into email.](../media/email-knowledge-article-insert-content.png "Insert an article into email by selecting either the Insert content icon from the search results or Insert article content from the preview pane")

     > [!NOTE]
     >
     > - To insert a knowledge article into a field that's enabled for the rich text editor, you must first configure the custom rich text editor for the field. Learn more in [Customize the email experience](../administer/customer-service-hub-user-guide-email-font-admin.md).
     > - If you add more than one field and then select **Insert Knowledge Article**, the knowledge article is inserted into the first field in the form by default.

   - If your administrator set up an external portal that supports a URL format, you can include a link. Learn more in [Configure knowledge management](../administer/set-up-knowledge-management-embedded-knowledge-search.md). To insert an article as a link in the email, select the **URL** icon for the article in the search results, or select **Insert URL** at the top of the article preview pane. This action inserts a link to the article into the body of your email and closes the **Select knowledge article to insert** page.

     > [!div class="mx-imgBorder"]
     > ![Insert a link to the content into email.](../media/email-knowledge-article-insert-url.png "Insert a link to an article into an email by selecting either the Insert URL icon from the search results or Insert URL at the top of the preview pane")

## Create and manage queues

Use queues to organize, prioritize, and monitor the progress of your work. In Dynamics 365 Customer Service, queues are containers that store anything that needs to be completed or requires an action. For example, you might use a queue for completing a task or closing a case. Learn more in [Create and manage basic queues for cases](../administer/set-up-queues-manage-activities-cases.md).

**Open Queues view**

In the Customer Service Hub site map, select **Service** > **Queues**. The queues view appears.

![Queues view.](../media/queues-view.png "Queues view")

- Use the dropdown lists to switch between the views and the various queues.
- Select a record in the queues view to:
  - **Edit** the record.
  - **Route** the record.
  - **Pick** the record. It's assigned to you and moved to your queue.
  - **Release** the record. It's assigned back to the queue owner for others to pick up.

Learn more about how to add a case to a queue in [Manage case queues and route cases](../use/customer-service-hub-user-guide-case-queues-and-routing.md).

## Create a new site

To create a new site, go to **Advanced find** ![Advanced find.](../media/advanced-find-icon.png "Advanced find"). Then, you can customize other forms (for example, Account) by adding this site field.

![Create a new site.](../media/add-site-to-any-entity-1a.png "Create New Site")

## Create a facility/equipment item

To create a new facility/equipment item, go to **Advanced find** ![Advanced find.](../media/advanced-find-icon.png "Advanced find"), where you can create the item.

![Create a new facility/equipment item.](../media/add-site-to-any-entity-1b.png "Create New Facility/Equipment")

## Related information

[Create and design forms for Customer Service Hub](../administer/create-design-forms-customer-service-hub.md)  
[Understand SLAs](../use/customer-service-hub-user-guide-case-sla.md)  
[Customer Service Hub app removal and migration FAQ](../administer/faq-csh-removal.md)  
[Migrate to Copilot Service workspace from deprecated or removed apps](../administer/migrate-to-csw.md)  
[Get started with Copilot Service workspace](csw-overview.md)

[!INCLUDE[footer-include](../../includes/footer-banner.md)]
