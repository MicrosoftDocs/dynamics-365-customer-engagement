---
title: Configure the email experience in customer engagement apps 
description: Learn how to configure the email editor, template builder, and signature builder in Dynamics 365 customer engagement apps.
ms.date: 12/04/2026
ms.topic: how-to
author: lalexms
ms.author: laalexan
ms.reviewer: laalexan
ms.service: dynamics-365-customer-service
---

# Customize the email experience

The email configuration experience enables users to be more effective and efficient when using email to communicate with customers. This article explains how to configure the email editor, email template builder, and email signature builder. These tools use the Rich Text Editor control.

> [!NOTE]
> If you're using the Activity Editor control, we recommend that you use the rich text editor control instead because the Activity Editor control is deprecated. Learn more in [Use the rich text editor control in Power Apps](/power-apps/maker/model-driven-apps/rich-text-editor-control#defaultsupportedprops). 

You can configure each instance of the email editor or builder independently to:

- Choose the fonts you want
- Set a default font
- Adjust the toolbar location and buttons
- Automatically increase the editor height to fit the content
- Access HTML
- Configure [the rich text editor control](/power-apps/maker/model-driven-apps/rich-text-editor-control) in email experiences (including email editor, email template builder, and signature builder)

## Configure the email form by using a web resource file

You can configure email by using a web resource file that can be modified as needed and then linked to the email form.

Enabling user-configured settings for an email form consists of the following steps:
1.	[Configure the web resource file](#configure-the-web-resource-file)
1.	[Enable the rich text editor control in the email form](#enable-the-rich-text-editor-control-in-the-email-form)

### Configure the web resource file

1. Access the web resource file by navigating to **Advanced settings** > **Customize the system** > **Web Resources**.

1. Use the filter to search for the web resource files, as shown in the following image.

   ![Filter to search for web resource files.](../media/email-custom-filters.png "Filter to search for web resource files.")

   There may be more than one file named msdyn_EmailRTEconfig_reference.js. One is the default, out-of-the-box configuration file that isn't modifiable. The other can be opened and used as a reference to create a new web resource file that hosts your configuration changes. 

1. Select the editable file. A new window is displayed. 
   
1. In the **Content** section, select **Text Editor**.
   
   An **Edit Content** window is displayed.
   
1. Copy the text in the **Source** field, and then close the window.

   ![Copy web resource file.](../media/email-copy-web-resource-file.png "Copy the web resource file.") 

1. Create a new web resource and paste the code you copied from the existing file into it.

1. Make any changes you want, and then select **Save and publish**.
   > [!NOTE]
   >  - A code editor such as Visual Studio Code can provide a better editing experience.
   >  - Several properties are available for modification and apply to the email form when you configure it. Learn more in [Rich Text Editor Properties](/power-apps/maker/model-driven-apps/rich-text-editor-control#rich-text-editor-properties).
   >  - Ensure that the **disableDefaultImageProcessing** property is set to **True** for inline images added to the editor to load properly in the recipient's email.
   >  - For spacing, formatting, or missing-column issues in the **Enhanced Email** form, see [Issues with email templates and formatting in Dynamics 365](/troubleshoot/dynamics-365/customer-service/email/email-templates-and-formatting-issues).

3.  Save the URL to the new web resource because you need it to map the new web resource file to the **Enhanced Email** form.
   
     ![Save web resource URL.](../media/email-web-resource-url.png "Save the web resource URL.")
5.  Navigate to **Customizations** > **Customize the system** > **Entity** > **Email** > **Forms**.
6.  Open the **Enhanced Email** form, double-click **Description**, and then navigate to the **Control** tab.
7.  Add the rich text editor control, select **Custom Configuration URL**, and then in the URL field, enter the URL from the new web resource file you created.
8.  Select **Save** and then **Publish All Customizations**.


### Enable the rich text editor control in the email form

1. Navigate to the email form properties: Select **Advanced settings** > **Customize the system** > **Entities** > **Email** > **Forms**.

   In this example, we add the web resource file to the **Enhanced Email** form.
   
    ![Add web resource file to Enhanced Email form.](../media/email-configure-enhanced-email.png "Add web resource file to Enhanced Email form.")
 
1. Select the form, and then double-click the **Description** field to enter the field properties.

1. If the rich text editor control isn't already added, select the **Controls** tab to add it.

1. Select the **Custom configuration control** and replace **singleLine.URL** with the web resource URL for the web resource file you created in the steps in the previous section.

   ![Replace singleLine.URL with the web resource URL.](../media/email-configure-custom-properties.png "Replace singleLine.URL with web resource URL.")

1. Select **Save** > **Publish**.
   
   The settings now apply to the form when you create an email.

>[!Note]
>If you're using a workflow to populate email content in rich text editor fields that aren't in Timeline and you experience issues with inline images not rendering properly, you must use the msdyn_EmailRTEconfig_reference.js web resource.

### Add the required permissions for related tables

 When customer service representatives (service representatives or representatives) have to create an email template based on a table, make sure that they have the required permissions to the related tables, such as **Account** table for the email template based on a case

### Add the language filter in the email template selection view

To enable the language filter for the [enhanced email template selection](/power-apps/user/insert-email-template#enhanced-email-template-selection-dialog) window, complete the following steps:

1. Navigate to **Settings** > **Advanced Settings**.
1. Select **Customizations** > **Customize the System**.
1. In **Solution: Default Solution**, expand **Entities**.
1. Expand **Email Template** and then select **Forms**.
1. On the **Active Forms**, select **Template gallery filter form**.
1. Drag and drop **Language**  from the available fields to the form. 
   > [!NOTE]
   >  **Language** is added to the form by default.
1. Select **Language** and then select **Change Properties**. 
1. In **Label**, select **Display label on the form**.
1. In **Visible**, select **Visible by default**. 
1. Save and publish the changes.

## Customize the enhanced email template selection experience

The [enhanced email template selection](/power-apps/user/insert-email-template#new-email-template-selection-window) window displays the **Select Record dialog** and allows service representatives to toggle between email template views. To enable these features, complete the following steps.

1. Navigate to **Advanced Settings** > **Email Configuration**.
1. Select **Email Configuration** > **Email Configuration Settings**.
1. In **Enhanced E-mail Template selection experience**, set **Enable Email Template views** and **Skip Select Record dialog** to **Yes**.

### Configure the default email template selection view

Perform the following steps to configure the default view for the [enhanced email template selection](/power-apps/user/insert-email-template#new-email-template-selection-window) window.

1. Navigate to **Settings** > **Advanced Settings**.
1. Select **Settings** > **Email Configuration** > **Email Configuration Settings**.
1. Set the **Default view** option for **Enhanced E-mail Template selection experience**.


### Related information

[Configure email](/power-platform/admin/settings-email)  
[Create an email template](../customer-service-hub-user-guide-email-create-template.md)  
[Insert an email template](../customer-service-hub-user-guide-email-insert-template.md)  
[Convert an email to a template](../customer-service-hub-user-guide-email-convert-template.md)  
[Use a signature in email](../customer-service-hub-user-guide-email-create-signature.md)  
[Email FAQ](../email-faqs.md)  


[!INCLUDE[footer-include](../../includes/footer-banner.md)]
