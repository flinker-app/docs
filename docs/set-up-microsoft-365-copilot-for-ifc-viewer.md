---
title: Set up Microsoft 365 Copilot for IFC Viewer
description: Grant admin consent so that users can chat with Microsoft 365 Copilot about IFC models in IFC Viewer. Covers licenses, the required Microsoft Graph permissions, verification, and data flow.
keywords: Microsoft 365 Copilot, IFC Viewer, admin consent, Microsoft Entra, Microsoft Graph permissions, SharePoint file handler, deployment, IT admin
canonical_url: https://docs.flinker.app/docs/set-up-microsoft-365-copilot-for-ifc-viewer.html
---

# Set up Microsoft 365 Copilot for IFC Viewer

Grant admin consent once so that users in your organization can chat with Microsoft 365 Copilot about IFC models in IFC Viewer. After that, users who open an IFC file from SharePoint or OneDrive can ask questions in the viewer's **Copilot** panel.

This setup is optional. Users can open and view IFC files without it. Only the chat waits for approval.

> [!IMPORTANT]
> Microsoft 365 Copilot in IFC Viewer is in beta. It uses a preview version of the Microsoft 365 Copilot Chat API, so behavior can change.

## Prerequisites

- The [IFC Viewer file handler for SharePoint](ifc-file-handler-for-sharepoint.md) is installed in your tenant.
- You are a Global Administrator or an Application Administrator in Microsoft Entra ID.
- A Microsoft 365 Copilot license is assigned to each user who will chat. You don't need a license yourself to grant consent.

## Grant admin consent

1. Sign in as an administrator and open an IFC file from SharePoint or OneDrive.
2. In the viewer, select **Copilot**.
3. Select **Grant Copilot permissions (admin)**. The Microsoft consent page opens in a new tab.
4. Review the permissions, and then select **Accept**.
5. Go back to the viewer tab. The viewer checks access again and turns on the chat.

The button appears when the panel shows the message "Administrator approval is required to enable Microsoft 365 Copilot." The consent applies to the same enterprise application as the file handler, so you don't install anything new.

## Permissions

The viewer requests these delegated Microsoft Graph permissions:

| Permission | Description |
|---|---|
| `Sites.Read.All` | Read items in all site collections |
| `Mail.Read` | Read user mail |
| `People.Read.All` | Read all users' relevant people lists |
| `OnlineMeetingTranscript.Read.All` | Read all transcripts of online meetings |
| `Chat.Read` | Read user chat messages |
| `ChannelMessage.Read.All` | Read user channel messages |
| `ExternalItem.Read.All` | Read items in external datasets |

Microsoft sets this list. The Microsoft 365 Copilot Chat API accepts a request only when all of these permissions are granted. For details, see the [Microsoft 365 Copilot Chat API documentation](https://learn.microsoft.com/microsoft-365/copilot/extensibility/api/ai-services/chat/copilotconversation-chat).

The permissions are delegated, so Microsoft 365 Copilot works with the access of the signed-in user and no more. The viewer uses the permissions only to send chat requests to Microsoft 365 Copilot. It does not read mail, chats, or meeting transcripts itself.

## Verify the setup

1. In the Microsoft Entra admin center, go to **Enterprise applications** > **IFC Viewer** > **Permissions**.
2. Check that the permissions in the table above are listed with admin consent.
3. Ask a licensed user to open an IFC file from SharePoint or OneDrive and select **Copilot**.
4. Check that the panel title shows **Microsoft 365 Copilot (Beta)** and that the user can send a message.

## Data flow

Use this summary for your security review.

- IFC files stay in the user's browser. The viewer does not upload them to Microsoft or to Flinker.
- The IFC tools run in the browser on the loaded model.
- The viewer sends chat messages, the names of the loaded files, and text results from the IFC tools to Microsoft 365 Copilot through Microsoft Graph. Tool results can contain model data, such as element names, quantities, and property values.
- Snapshots and other images stay in the viewer.
- Chat messages and tool results are not sent to the Flinker AI service.
- Microsoft processes the conversation under your organization's Microsoft 365 Copilot terms and policies.

For the general data flow of IFC Viewer, see [Architecture and data protection](ifc-viewer-architecture-and-data-protection.md).

## Next steps

- [Show users how to use Microsoft 365 Copilot in IFC Viewer](microsoft-365-copilot-in-ifc-viewer.md)
- [Compare the AI assistants for IFC models](ai-assistants-for-ifc.md)
- [Review the admin deployment overview](it-admin-quickstart.md)
