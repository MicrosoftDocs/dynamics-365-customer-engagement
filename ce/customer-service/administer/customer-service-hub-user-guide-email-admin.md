---
title: Configure email
description: Learn how to configure enhanced email settings, attachment limits, and blocked file types for email in Dynamics 365 customer engagement apps.
ms.date: 12/04/2026
ms.topic: how-to
author: lalexms
ms.author: laalexan
ms.reviewer: laalexan
ms.service: dynamics-365-customer-service
---

# Configure email

[!INCLUDE[cc-feature-availability-cs-only](../../includes/cc-feature-availability-cs-only.md)]

Email is a communication channel that customers and customer service representatives (service representatives, representatives) use throughout the support lifecycle to send confirmations, case IDs, attachments, and other communications.

In customer engagement apps, system administrators can configure enhanced email settings, attachment limits, and blocked file types so that users can create and manage email from the timeline.

The following email configuration options are available:	
- [Configure the email form order](#configure-the-email-form-order): Allow users to access email capabilities and create an option on the command bar.
- [Enable the enhanced email experience](#enable-the-enhanced-email-experience): Allow users to use broader email functionality, such as expand the email editor pop-up window, apply predefined templates, and insert attachments to email.
- [Configure email attachments size limitations](#configure-email-attachment-size-limitations): Manage file size limits for email attachments.
- [Configure the attachment tiles thumbnail layout](#configure-attachment-tiles-thumbnail-layout): Configure the visual layout of attachments and the number of attachments to show per page.
- [Change the number of attachments to show per page](#change-the-number-of-attachments-to-show-per-page): Configure how many attachments you want to show.
- [Manage blocked attachment file types](#manage-blocked-attachment-file-types): Configure the types of file types you want to block users from being able to upload as email attachments.

## Configure the email form order

Email must be enabled for users so they can view and access it. When email is enabled, it shows as an option on the command bar.	

To enable email:

1. In Power Apps, go to **Settings** > **Advanced Settings**.
1. From the top menu, select **Settings** > **Customizations**.
1. Select **Customize the System**.
1. Expand **Entities**, select and expand **Email**, and then select **Forms**.
1. On the command bar, select **Form Order**, and then select **Main Form Set** from the drop-down list.
1. The **Form Order** window appears, which displays the enabled email forms that are available. If **Enhanced email** doesn't display at the top of the list, use the arrows to move it up so it displays first on the list, and then select **OK**.

   > [!Note] 
   > Both the Navigate-to and Contextual (pop-up) email experience use the same **Form Order**.

1.	When you complete your updates, select **Publish All Customizations** in the top-left corner to display the changes.


## Enable the enhanced email experience	

Enhanced email is enabled by default. You can turn on enhanced email for the timeline at the organization level so that users can access the enhanced email experience. 

1. In your customer engagement app, go to **Settings** > **Advanced Settings**.

2. Select **Settings** > **Administration**.

3. Select **System Settings**. The **System Settings** window is displayed.
 
4. Select the **Email** tab, scroll down to the **Enhanced email for Timeline** section, and then select the check box.  

5.	Select **OK** to save your global organizational setting and close the window.	

## Configure email attachment size limitations

You can manage file size limits for email file attachments by completing the following steps: 

1. In Power Apps, select **System Settings**.

2. In the **System Settings** display window that appears, go to the **Email** tab.

3. Scroll down to the  **Set file size limit for attachments** section, set the maximum file size for attachments, and then select **OK**.

  > [!Note] 	
  > The default file size limit for attachments is 5 MB. The size limit for attachments can be increased to a maximum of 132 MB per file.

## Configure email pop-up window

When a representative selects **New Email** from the Timeline, you can choose to display the email editor either as a pop-up window or in a new tab. If you enable the email pop-up editor setting, representatives see the following experience:

   :::image type="content" source="../media/email-popup-mini.png" alt-text="Email editor open as a pop-up window over the timeline." lightbox="../media/email-popup.png":::

Perform the following steps to display the email editor as a pop-up window:

1. Select  **Settings** > **Advanced Settings**.
2. Select **System** > **Administration**. 
3. Select **System Settings**. 
2. In the **System Settings** window that appears, go to the **Email** tab.
3. In the **Enhanced email for Timeline** section, select **Multitask, compose, and save drafts using email pop-up windows when creating email from timeline**, and then select **OK**.

## Configure attachment tiles thumbnail layout

You can configure the attachment tiles thumbnail layout in email by selecting the Email entity form for enhanced email from the Advanced settings menu.

1. In Power Apps, go to **Advanced Settings**.

2. Select **Customizations** > **Customize the System**.

3. Select **Entities** > **Email** > **Forms** > **Enhanced Email**.

4. Double-click the **Attachment** area of the form to show the **Properties** dialog.

5. If the **Read Only Grid** control isn't already present, add it by selecting the **Controls** tab and then selecting **Add Control**.

6. After you add the **Read Only Grid**, you can select it to set the properties you want. Choose from the following:
  - **Reflow Behavior**: Determines whether the layout of a grid changes to a list layout when not enough space is available.
    - **Reflow**: Shown in list mode or grid mode, depending on the available size.
    - **List Only**: Shown in list mode only.
    - **Grid Only**: Shown in grid mode only.
  - **Attachment List Style**: The way individual attachments are displayed in list mode (for the Attachment entity only)
    - **Grid**: Shown in block with multiple attachments per row.
    - **Rows**: Default experience with a single attachment per row.

For example, we set **Reflow behavior** to **List Only** and **Attachment list style** to **Rows**.

   ![Set Reflow behavior and Attachment list style.](../media/list-attachment-style.png "Set Reflow behavior and Attachment list style.")

These settings display attachments as follows:

   ![Attachments display.](../media/list-attach-list-display.png "Attachments display.")

Changing to **List** and **Grid** shows the following attachment layout:

   ![List and Grid layout.](../media/list-grid-layout.png "List and Grid layout.")

## Change the number of attachments to show per page

You can configure the maximum number of attachments to show per page. Adjust the settings on the **Formatting** tab of the **List or Chart properties** dialog. For example, if you set the **Number of Rows** property to 4, and then have more than four attachments per email, the rest of the attachments paginate and you can then use the arrow buttons to view them.  

## Manage blocked attachment file types

You can configure the attachment file types you want to block to prevent users from uploading certain files. 

1. In Power Apps, go to **Advanced settings**.

2. Select **System** > **Administration** > **System Settings**.

3. On the **General** tab, scroll down to **Set blocked file extensions for attachments**.

4. Type one or more file extensions you want to block. Users who try to upload a blocked file type see an error message that tells them the attachment is blocked.

### Related information

[Use email](../customer-service-hub-user-guide-email-overview.md)<br>
[Create an email template](../customer-service-hub-user-guide-email-create-template.md)<br>
[Insert an email template](../customer-service-hub-user-guide-email-insert-template.md)<br>
[Convert an email to a template](../customer-service-hub-user-guide-email-convert-template.md)<br>
[Use a signature in email](../customer-service-hub-user-guide-email-create-signature.md)<br>
[Email FAQ](../email-faqs.md)


[!INCLUDE[footer-include](../../includes/footer-banner.md)]
