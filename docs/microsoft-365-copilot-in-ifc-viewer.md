---
title: Use Microsoft 365 Copilot in IFC Viewer
description: Chat with your organization's Microsoft 365 Copilot about IFC models that you open from SharePoint or OneDrive. Learn what you need, how to start, what is sent to Microsoft, and how to fix common messages.
keywords: Microsoft 365 Copilot, IFC Viewer, Copilot for IFC, IFC, BIM, SharePoint, OneDrive, AI assistant
canonical_url: https://docs.flinker.app/docs/microsoft-365-copilot-in-ifc-viewer.html
---

# Use Microsoft 365 Copilot in IFC Viewer

Open an IFC file from SharePoint or OneDrive and ask your organization's Microsoft 365 Copilot about it. You type a question in the viewer's **Copilot** panel, and Copilot answers with counts, lists, reports, and views of the model.

> [!IMPORTANT]
> Microsoft 365 Copilot in IFC Viewer is in beta. Check important results before you use them.

## What you need

- A work or school account with a Microsoft 365 Copilot license.
- An IFC file in SharePoint or OneDrive that opens in IFC Viewer when you select its name.
- A one-time approval by your administrator. If the chat asks for administrator approval, send your administrator the [setup guide](set-up-microsoft-365-copilot-for-ifc-viewer.md).

If you don't have a Microsoft 365 Copilot license, use [Copilot for IFC](copilot-for-ifc.md) instead.

## Start a chat

1. In SharePoint or OneDrive, select the name of an IFC file. The file opens in IFC Viewer.
2. Select **Copilot**. The panel title shows **Microsoft 365 Copilot (Beta)**.
3. Type your question, and then send it.
4. Read the answer. To see what Copilot did, expand the steps above the answer.

Try prompts like these:

```text
How many walls, doors, and windows are in this model?
List all spaces with their areas as a CSV file.
Which doors have no fire rating?
Hide everything except the load-bearing walls.
```

To stop a running request, select **Stop**. To start a new conversation, select **Clear chat**.

## If Copilot asks you to sign in

The viewer normally uses the account that you are already signed in with. If the panel shows "Sign in through Account to use Copilot", connect your account:

1. In the viewer, select **Account**.
2. Select **Connect Microsoft 365 Copilot**. If you were connected before, select **Sign in** instead.
3. Sign in with your work or school account.
4. Go back to the **Copilot** panel.

If you use more than one Microsoft account in the same browser, select the account that has the Microsoft 365 Copilot license.

## What is sent to Microsoft

Your IFC file stays in your browser. It is not uploaded.

Copilot receives your messages, the names of the loaded files, and the text results of the IFC tools that run in your browser. These results can contain model data, such as element names, quantities, and property values. Snapshots and other images stay in the viewer.

The chat is cleared when you reload the page, select **Clear chat**, or change the Microsoft account.

## Differences from Copilot for IFC

You ask the same kinds of questions in both assistants. These things are different with Microsoft 365 Copilot:

- Your organization's Microsoft 365 Copilot answers, not the Flinker AI service.
- You need a Microsoft 365 Copilot license and a work or school account.
- You can't choose a model.
- You can't paste images into the chat.
- Copilot can't look at snapshots of the model, so it can't check a view visually.
- The answer appears when it is complete.

For a full comparison, see [AI assistants for IFC models](ai-assistants-for-ifc.md).

## Troubleshooting

| Message | What to do |
|---|---|
| Sign in through Account to use Copilot. | Select **Account**, and then connect or sign in. See [If Copilot asks you to sign in](#if-copilot-asks-you-to-sign-in). |
| Administrator approval is required to enable Microsoft 365 Copilot. | Send your administrator the [setup guide](set-up-microsoft-365-copilot-for-ifc-viewer.md). You can keep viewing the model in the meantime. |
| Microsoft 365 Copilot requires a licensed work or school account and admin consent for Graph permissions. | Ask your administrator to check that a Microsoft 365 Copilot license is assigned to your account. |
| Couldn't check Copilot access. Check your connection and try again. | Check your network connection, and then reload the page. |
| This Microsoft Copilot conversation is no longer available. Send your message again to start a new one. | Send your message again. |
| Microsoft Copilot is receiving too many requests. Wait a moment, then send your message again. | Wait a moment, and then send your message again. |
| Microsoft Copilot returned an invalid IFC tool request. No tool was executed. | Send your message again, or rephrase it. |

## Next steps

- [Compare the AI assistants for IFC models](ai-assistants-for-ifc.md)
- [Learn what Copilot for IFC can do](copilot-for-ifc.md)
- [Set up Microsoft 365 Copilot for IFC Viewer](set-up-microsoft-365-copilot-for-ifc-viewer.md)
