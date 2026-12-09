---
title: AI assistants for IFC models
description: Ask questions about IFC models in plain language. Compare Copilot for IFC, Microsoft 365 Copilot in IFC Viewer, and your own AI app with IFC MCP, and choose the option that fits how you work.
keywords: AI assistant for IFC, Copilot for IFC, Microsoft 365 Copilot, IFC MCP, Claude Desktop, ChatGPT Desktop, VS Code, BIM, IFC Viewer
canonical_url: https://docs.flinker.app/docs/ai-assistants-for-ifc.html
---

# AI assistants for IFC models

Ask questions about an IFC model in plain language and get answers, tables, reports, and views. You don't need to know IFC classes or write code.

There are three ways to do this. They all use the same IFC tools, so you can ask the same kinds of questions in each one. The difference is where you chat and which AI service answers.

## Choose your assistant

| If you want to | Use | Setup |
|---|---|---|
| Chat next to the model, with nothing to install | [Copilot for IFC](copilot-for-ifc.md) | None |
| Use your organization's Microsoft 365 Copilot for IFC files in SharePoint or OneDrive | [Microsoft 365 Copilot in IFC Viewer](microsoft-365-copilot-in-ifc-viewer.md) (Beta) | An administrator approves it once |
| Use your own AI app, such as Claude Desktop, ChatGPT Desktop, Cursor, or VS Code | [IFC MCP](ifc-mcp.md) | On Windows, [connect the app from Open IFC Viewer](use-open-ifc-viewer-with-ai-apps.md). On other systems, [set up IFC MCP](ifc-mcp-setup.md) with Node.js. |

If you're not sure, start with Copilot for IFC. You can open a model and ask your first question in a minute.

## What you can ask

Every option can answer questions like these:

```text
How many walls, doors, and windows are in this model?
Give me a room schedule with areas as a CSV file.
Which doors have no fire rating?
Show me a top-down plan view of the first floor.
Find elements with missing names or classifications.
```

The assistant counts and lists elements, reads properties and quantities, checks model quality, creates reports, sets up views, and can write changes to a copy of the IFC file.

## How the options compare

| | Copilot for IFC | Microsoft 365 Copilot in IFC Viewer | Your own AI app with IFC MCP |
|---|---|---|---|
| Where you chat | **Copilot** panel in IFC Viewer | **Copilot** panel in IFC Viewer | Your AI app, such as Claude Desktop or VS Code |
| Where the IFC file stays | In your browser | In your browser | On your computer |
| Who processes the chat | Flinker service on Microsoft Azure AI | Your organization's Microsoft 365 Copilot | The provider of your AI app |
| What you need | Nothing. A Pro subscription is optional. | A Microsoft 365 Copilot license and admin approval | An AI app that supports MCP |

In every option, the IFC file itself is not uploaded. The assistant receives your messages and the results of the IFC tools, which can contain model data such as element names and property values.

## For administrators

Microsoft 365 Copilot in IFC Viewer needs admin consent before users can chat. See [Set up Microsoft 365 Copilot for IFC Viewer](set-up-microsoft-365-copilot-for-ifc-viewer.md).

To roll out the Windows app to many users, see [Deploy Open IFC Viewer for Windows](deploy-open-ifc-viewer-for-windows.md).

## Next steps

- [Start with Copilot for IFC](copilot-for-ifc.md)
- [Use Microsoft 365 Copilot in IFC Viewer](microsoft-365-copilot-in-ifc-viewer.md)
- [Learn what IFC MCP can do](ifc-mcp.md)
- [Connect IFC MCP from Open IFC Viewer for Windows](use-open-ifc-viewer-with-ai-apps.md)
- [Set up IFC MCP manually](ifc-mcp-setup.md)
