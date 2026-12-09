---
title: Use Open IFC Viewer for Windows with AI apps
description: Connect Claude Desktop, ChatGPT Desktop, Cursor, Windsurf, or VS Code to Open IFC Viewer for Windows, and then open, analyze, and review local IFC models from a chat.
keywords: Open IFC Viewer, Windows, AI apps, IFC MCP, MCP, Claude Desktop, ChatGPT Desktop, Cursor, Windsurf, VS Code, Connect AI app
canonical_url: https://docs.flinker.app/docs/use-open-ifc-viewer-with-ai-apps.html
---

# Use Open IFC Viewer for Windows with AI apps

Connect an AI app to Open IFC Viewer for Windows to work with local IFC models from a chat. The assistant can open a model in the viewer, answer questions about it, create reports, and set up views.

The viewer includes [IFC MCP](ifc-mcp.md), the local server that gives AI apps their IFC tools. You do not need to install Node.js or edit a configuration file.

## Prerequisites

- [Open IFC Viewer for Windows](open-ifc-viewer-for-windows.md) from the [Microsoft Store](https://apps.microsoft.com/detail/9NDXQRVVRQ0J), version 1.0.11 or later. For large user groups, see [Deploy Open IFC Viewer for Windows to your organization](deploy-open-ifc-viewer-for-windows.md).
- One of the supported AI apps, installed and signed in.
- An IFC file on your computer or on a drive that you can reach from File Explorer.

## Supported AI apps

The **Connect AI app** menu lists these apps:

- ChatGPT Desktop
- Claude Desktop
- Cursor
- Windsurf
- VS Code
- VS Code Insiders

For other MCP clients, or for macOS and Linux, [set up IFC MCP](ifc-mcp-setup.md) manually.

## Connect an AI app

1. Start Open IFC Viewer.
2. In the title bar, select **Connect AI app**.
3. Next to your AI app, select **Connect**. The status changes to **Restart app**.
4. Quit the AI app completely, including from the system tray.
5. Open the AI app again.
6. If the AI app asks whether to trust or start the `ifc-mcp` server, allow it.

![Screenshot of the Connect AI app menu in Open IFC Viewer with a Connect action for each supported AI app](/_media/open-ifc-viewer-connect-ai-app-menu.png)

After you select **Connect**, the title bar reminds you to restart the AI app.

![Screenshot of the Connect AI app menu after connecting Claude Desktop, showing the Restart app status and the Disconnect all action](/_media/open-ifc-viewer-restart-ai-app.png)

When the AI app starts using the viewer, the title bar shows the app name followed by **connected**, for example **Claude Desktop connected**.

## Check the connection status

Open the **Connect AI app** menu to see the status of each AI app.

| Status | Meaning | What to do |
|---|---|---|
| **Connect** | The AI app is not connected to the viewer. | Select **Connect**. |
| **Restart app** | The connection is saved, but the AI app has not loaded it yet. | Quit the AI app completely and open it again. |
| **Ready** | The AI app is connected. | Open the AI app and start a chat. |
| **Connected** | The AI app is using the viewer now. | Ask about your IFC file in the chat. |
| **Reconnect** | The connection belongs to an older version of the viewer. | Select **Reconnect**, and then restart the AI app. |

## Work with an IFC model from a chat

1. Start a new chat in the connected AI app.
2. Ask the assistant to open your model, and include the full path of the IFC file.
3. If the AI app asks for permission to use the IFC MCP tools, allow it.
4. Check that the model appears in the Open IFC Viewer window.
5. Ask follow-up questions in the same chat.

The assistant cannot browse your files. It only works with the files that you name in the chat. To copy a full path in File Explorer, right-click the file and select **Copy as path**.

Use a prompt like this one. Replace the path with the path of your own IFC file.

```text
Open "C:\Users\Christian\Downloads\Clinic_Architectural.ifc" in the IFC viewer.
Count the walls, doors, windows, and spaces in this model.
Find elements with missing names or classifications.
Show me a top-down plan view of the first floor.
Create a CSV room-area report from this model.
```

You can send these requests one at a time or together in one message. The assistant shows each step where it uses IFC MCP, and then summarizes the result.

The viewer shows the model and the requested view. The following screenshot shows the result of this prompt, with Claude Desktop on the left and Open IFC Viewer on the right. The viewer title bar shows **Claude Desktop connected**, and the viewer shows the first floor plan that the assistant set up.

![Screenshot of a Claude Desktop chat beside Open IFC Viewer. The chat uses IFC MCP to count elements and create a room-area report, and the viewer shows the first floor plan with Claude Desktop connected in the title bar](/_media/open-ifc-viewer-claude-desktop-side-by-side.png)

## What to expect

- The model opens in the Open IFC Viewer window, not in a browser tab. The viewer starts automatically if it is closed.
- The assistant analyzes a private copy of the model. Your original IFC file is not changed.
- Analysis and viewing support `.ifc` and `.ifczip` files. Views are applied from `.bcf` and `.bcfzip` files.
- When you ask for a view, the assistant creates a BCF viewpoint and applies it. The viewer sends a screenshot back so the assistant can check the result.
- Reports and new IFC or BCF files are returned as temporary download links. Save the files that you want to keep.
- Large IFC files can take more than a minute to process.
- A session ends after one hour without an IFC request. If that happens, ask the assistant to open the model again.

## Avoid duplicate IFC MCP servers

Use one IFC MCP connection for each AI app. If you added IFC MCP manually before, for example with `npx -y ifc-mcp`, the AI app can show the IFC tools twice or open models in a browser tab.

When you select **Connect**, the viewer replaces an existing server entry named `ifc-mcp`. Remove entries with another name, such as `IFC MCP` in VS Code, in the MCP settings of the AI app.

| Setup | Node.js required | Where models open |
|---|---|---|
| **Connect AI app** in Open IFC Viewer for Windows | No | Open IFC Viewer window |
| Manual setup with `npx -y ifc-mcp` | Yes | Local browser viewer |

## Reconnect after a viewer update

The Microsoft Store updates Open IFC Viewer automatically. After an update, the title bar shows **Reconnect AI app** because the saved connection points to the previous version.

1. Start Open IFC Viewer.
2. In the title bar, select **Reconnect AI app**.
3. Next to your AI app, select **Reconnect**.
4. Quit the AI app completely and open it again.

## Disconnect AI apps

1. In the title bar, select the AI app button. It shows the current status, for example **Claude Desktop ready**.
2. Select **Disconnect all**.
3. Restart the AI apps that were connected.

**Disconnect all** removes the viewer from every listed AI app.

## Privacy

IFC MCP runs on your computer. Your IFC file is read locally, and the model stays in the viewer on your device.

> [!IMPORTANT]
> Your AI app may send your prompts, generated code, and the returned results to its model provider. Results can include model data, such as element names, property values, and screenshots of views. Review your organization's AI policy before you use sensitive project data.

For details, see [IFC MCP privacy and security](ifc-mcp.md#privacy-and-security).

## Troubleshooting

### The status stays on Restart app

Quit the AI app completely. Many AI apps keep running in the system tray after you close the window. Right-click the tray icon and select the quit option, and then open the app again.

Some AI apps start IFC MCP only when a chat needs it. Start a new chat and ask to open an IFC file.

### The IFC tools do not appear in the chat

Start a new chat after you restart the AI app. In AI apps with tool permissions for each chat, turn on the `ifc-mcp` tools.

If the tools are still missing, open the **Connect AI app** menu and check that the status is **Ready** or **Connected**.

### The model opens in a browser tab

The AI app is using a manually added IFC MCP server. Remove that server from the MCP settings of the AI app, and then select **Connect** in Open IFC Viewer again. See [Avoid duplicate IFC MCP servers](#avoid-duplicate-ifc-mcp-servers).

### The assistant cannot find or open the file

Give the full path of the file, including the drive letter and the file extension. Check that the file is an `.ifc` or `.ifczip` file and that you can open it from File Explorer.

### The title bar shows Reconnect AI app

The viewer was updated. Follow the steps in [Reconnect after a viewer update](#reconnect-after-a-viewer-update).

## Next steps

- [Learn what Open IFC Viewer for Windows can do](open-ifc-viewer-for-windows.md)
- [Learn what IFC MCP can do](ifc-mcp.md)
- [Set up IFC MCP manually for other MCP clients](ifc-mcp-setup.md)
- [Learn about BCF viewpoints and view states](bcf-viewpoints.md)
