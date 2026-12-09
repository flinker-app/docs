---
title: Deploy Open IFC Viewer for Windows to your organization
description: Learn how an administrator deploys and pre-installs the Open IFC Viewer desktop app for large user groups with Microsoft Intune, WinGet, or the Microsoft Store.
keywords: Open IFC Viewer, Windows, desktop app, Microsoft Intune, Microsoft Store, WinGet, pre-install, deployment, admin
canonical_url: https://docs.flinker.app/docs/deploy-open-ifc-viewer-for-windows.html
---

# Deploy Open IFC Viewer for Windows to your organization

Open IFC Viewer is the Windows desktop app for reviewing IFC models, BCF issues, IDS checks, drawings, and point clouds from local files. It is published in the Microsoft Store by Flinker Apps.

Use this article to install the app for many users at once. Microsoft Intune is the recommended method because it pre-installs the app and needs no action from users.

> [!div class="nextstepaction"]
> [View Open IFC Viewer in the Microsoft Store](https://apps.microsoft.com/detail/9NDXQRVVRQ0J)

## Before you deploy

Check these requirements before you assign the app:

- Devices run Windows 10 or Windows 11 on a 64-bit (x64) processor.
- Devices can reach the Microsoft Store to download the app and its updates.
- Devices can reach `https://cdn.flinker.app`. The app loads its viewer from this address when it starts.
- Devices can reach `https://viewer.flinker.app` if users sign in to a Flinker account. Sign-in is optional.
- A pilot group has tested the app with representative IFC files.

## Choose a deployment method

| Method | Use it when | Who installs |
|---|---|---|
| Microsoft Intune | You manage devices with Intune and want the app pre-installed for user or device groups. | An Intune administrator assigns the app. |
| WinGet | You use scripts or another deployment tool that can run a command for each user. | A script runs in the user's session. |
| Microsoft Store | Users are allowed to install Store apps themselves. | Each user installs the app. |

The Microsoft Store product ID for all three methods is `9NDXQRVVRQ0J`.

## Option 1: Deploy with Microsoft Intune

Add Open IFC Viewer as a Microsoft Store app and assign it as required. Intune then installs the app without user action.

1. Sign in to the [Microsoft Intune admin center](https://intune.microsoft.com).
2. Select **Apps** > **All Apps** > **Create**.
3. Under **Store app**, select **Microsoft Store app (new)**, and then choose **Select**.
4. Select **Search the Microsoft Store app**.
5. Search for `Open IFC Viewer` or for the product ID `9NDXQRVVRQ0J`.
6. Confirm that the publisher is **Flinker Apps**, select the app, and then choose **Select**.
7. For **Install behavior**, select **System** to pre-install the app for every user who signs in to the device. Select **User** to install it only for the assigned user.
8. Select **Next**.
9. Under **Required**, select **Add group**, **Add all users**, or **Add all devices**.
10. Select **Next**, review the settings, and then select **Create**.

Use **System** for shared devices, such as meeting room or site office PCs. The app then installs automatically for each user who signs in. Do not mix **System** and **User** assignments for the same devices.

To let users install the app on demand, assign it as **Available for enrolled devices** instead of **Required**. Users then install it from the Company Portal.

> [!NOTE]
> Intune can install Microsoft Store apps even when the **Turn off the Store application** policy blocks the Microsoft Store app for users.

For details about this app type, see [Add Microsoft Store apps to Microsoft Intune](https://learn.microsoft.com/intune/intune-service/apps/store-apps-microsoft).

## Option 2: Install with WinGet

Use WinGet when a script or another deployment tool installs apps. Run the command in the user's session, because the app installs for the user who runs it.

```powershell
winget install --id 9NDXQRVVRQ0J --source msstore --accept-package-agreements --accept-source-agreements
```

The two `--accept` options skip the license prompts, so the command can run without user input.

To confirm the Store listing before you install, run:

```powershell
winget show --id 9NDXQRVVRQ0J --source msstore
```

## Option 3: Let users install from the Microsoft Store

Share the [Open IFC Viewer Store link](https://apps.microsoft.com/detail/9NDXQRVVRQ0J) with users who are allowed to install Store apps. The app is free and does not require an account.

## Verify the deployment

1. Sign in to a test device as an assigned user.
2. Open **Start**, search for **Open IFC Viewer**, and open the app.
3. Select **Open IFC file** and open a test model.
4. In File Explorer, right-click an `.ifc` file and select **Open with** > **Open IFC Viewer**.

## Keep the app up to date

The Microsoft Store updates Open IFC Viewer automatically. This also applies to apps that Intune or WinGet installed.

Do not enable the **Turn off Automatic Download and Install of updates** policy on these devices. With that policy, the app stays on the installed version.

After an update, users who connected an AI app see **Reconnect AI app** in the title bar. They select it once to update the connection. See [Use Open IFC Viewer for Windows with AI apps](use-open-ifc-viewer-with-ai-apps.md#reconnect-after-a-viewer-update).

## File types the app opens

Open IFC Viewer registers as an **Open with** app for these file types. Users can also set it as the default app for a file type in Windows.

| File type | Use |
|---|---|
| `.ifc`, `.ifczip` | IFC models |
| `.bcf`, `.bcfzip` | BCF issues and viewpoints |
| `.ids` | IDS validation files |
| `.pdf`, `.dxf`, `.dwg` | Plans and drawings |
| `.las`, `.laz`, `.ply`, `.xyz` | Point clouds |

## Data protection

Open IFC Viewer opens files from the device and processes them on the device. Model files are not uploaded to Flinker. Users do not need an account to open and review files.

The app needs an internet connection to load the viewer and to use online examples, maps, and connected services. Optional connected features, such as Copilot and account sign-in, use online services.

For the full data flow, see [Architecture and data protection](ifc-viewer-architecture-and-data-protection.md).

## AI apps

Users can connect AI apps, such as Claude Desktop or ChatGPT Desktop, to the viewer. The connection is set up for each user from the **Connect AI app** menu. It does not need administrator rights or a Node.js installation.

The AI app may send prompts and results to its model provider. Review your organization's AI policy before you recommend this workflow. See [Use Open IFC Viewer for Windows with AI apps](use-open-ifc-viewer-with-ai-apps.md).

## Remove the app

In Intune, assign the app to a group as **Uninstall**. With WinGet, run:

```powershell
winget uninstall --name "Open IFC Viewer"
```

## Next steps

- [Use Open IFC Viewer for Windows with AI apps](use-open-ifc-viewer-with-ai-apps.md)
- [Review the admin deployment overview](it-admin-quickstart.md)
- [Learn about IFC model review](ifc-viewer.md)
