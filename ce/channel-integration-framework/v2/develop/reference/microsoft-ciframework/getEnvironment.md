---
title: getEnvironment (JavaScript API Reference) for Microsoft Dynamics 365 Channel Integration Framework 2.0 
description: Includes reference information such as description, syntax, and parameters for the getEnvironment method in JavaScript API Reference for Dynamics 365 Channel Integration Framework 2.0.
ms.date: 12/02/2026
ms.topic: reference
author: gandhamm
ms.author: mgandham
ms.reviewer: mgandham
ms.custom: bap-template 
ai-usage: ai-assisted
---

# getEnvironment (JavaScript API Reference) for Dynamics 365 Channel Integration Framework 2.0

[!INCLUDE[getEnvironment](../../../../v1/develop/reference/microsoft-ciframework/Includes/getEnvironment-description.md)]

> [!NOTE]
> In Channel Integration Framework 2.0 multisession apps, a channel provider can get the current record's ID only when the active session belongs to that provider. If the session belongs to a different provider or isn't associated with the calling provider, `getEnvironment()` still succeeds, but doesn't include the record ID.

[!INCLUDE[token-getEnvironment](../../../../shared/token-getEnvironment.md)]

## Example

```Javascript
Microsoft.CIFramework.getEnvironment().then(
    function (result) {
        // result will have the information about environment.
        console.log(result)
    },
    function (error) {
        // code handling for promise failure
        console.log(error)
    });
```

[!INCLUDE[footer-include](../../../../../includes/footer-banner.md)]
