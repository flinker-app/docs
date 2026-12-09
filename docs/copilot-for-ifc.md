---
title: Copilot for IFC
description: Copilot for IFC is the AI assistant in IFC Viewer. Open a model, ask in plain language, and get counts, tables, reports, views, and new IFC or BCF files, while your IFC files stay in your browser.
keywords: Copilot for IFC, IFC Viewer, IFC, BIM, AI assistant, quantity takeoff, BCF, model check, IfcOpenShell, Python, CSV
canonical_url: https://docs.flinker.app/docs/copilot-for-ifc.html
---

# Copilot for IFC

Copilot for IFC is the AI assistant in IFC Viewer. Open a model, select **Copilot**, and ask your question in plain language. Copilot answers with counts, tables, reports, and views of the model, and it can create new IFC and BCF files.

You don't need to know IFC classes or write code.

> [!div class="nextstepaction"]
> [Open IFC Viewer](https://viewer.flinker.app/)

> [!NOTE]
> Your IFC files stay in your browser. Copilot sends only your chat and the analysis results to the AI service. See [Privacy](#privacy).

## Where you find Copilot

The **Copilot** panel is part of these apps:

- The [online IFC Viewer](https://viewer.flinker.app/) in your browser.
- [IFC Viewer for Microsoft Excel](ifc-viewer-for-microsoft-excel.md).
- [Open IFC Viewer for Windows](open-ifc-viewer-for-windows.md).

For IFC files that you open from SharePoint or OneDrive, the panel uses your organization's Microsoft 365 Copilot. See [Use Microsoft 365 Copilot in IFC Viewer](microsoft-365-copilot-in-ifc-viewer.md).

## Start a chat

1. Open the [online IFC Viewer](https://viewer.flinker.app/).
2. Open one or more IFC files.
3. Select **Copilot**. The panel opens next to the model.
4. Select one of the suggested prompts, or type your own question.
5. Send the message.
6. Read the answer, and ask follow-up questions in the same chat.

If you have no model at hand, open the **Copilot** panel without a file. The suggested prompts can open a sample building or create a new model for you.

## What you can ask

| Task | Example prompt |
|---|---|
| Count and list elements | "How many walls, doors, and windows are in this model?" |
| Create a quantity takeoff | "Prepare a quantity takeoff by storey and IFC class, and export it as CSV." |
| Check model quality | "Check names, types, and classifications, and show the confirmed issues as BCF topics." |
| Find elements by property | "Which doors have no fire rating? Highlight them in the viewer." |
| Set up views | "Create BCF views for each storey, and color the structural elements." |
| Create charts | "Plot the distribution of space areas for each storey." |
| Create or edit IFC files | "Extract the spaces into a new IFC file, and load it in the viewer." |
| Ask about an image | "Here is a screenshot of a detail. Which elements in the model match it?" |

Start with a simple question, and then refine it. Copilot keeps the context of the chat, so you can ask follow-up questions like "Now only for the first floor".

## Work with the results

Copilot shows its work and its results in the chat:

- The answer appears as text and tables. To reuse it, select **Copy response**.
- The **Worked for** row above the answer lists the steps that Copilot ran. Expand a step to see the code and its output.
- Reports and new files appear as a file list with a **Download** action. This includes CSV reports, charts, IFC files, and BCF files.
- Views are applied in the viewer. Copilot creates a BCF viewpoint, applies it, and checks the result in a snapshot of the model.

Copilot doesn't change your original IFC file. Edits are written to a new file that you can download or load in the viewer.

## Add images to a message

Paste an image into the chat input to send it with your question, for example a screenshot, a sketch, or a detail from a drawing.

You can use PNG, JPEG, WebP, and GIF images. A message can contain up to eight images with a total size of 5 MB.

## Choose a model

Use the model list below the chat input to choose the AI model for your next message.

The standard model is free and is a good choice for quick answers to everyday questions. Pro models are made for complex work and multi-step tasks. To use them, sign in and upgrade. See [Copilot for IFC Pro](copilot-for-ifc-pro.md).

## Stop or clear a chat

- To cancel a running request, select **Stop**. Copilot keeps the progress, so you can send a new message to continue.
- To start a new conversation, select **Clear chat**.

The chat is kept only while the page is open. It is cleared when you reload the page.

## Privacy

Your IFC files stay in your browser. Copilot reads the model with IFC tools that run locally, and the files are not uploaded.

Copilot uses Microsoft Azure AI to process your chat and the analysis results for the duration of the request. The results can contain model information, such as element names, quantities, and property values. Your data is not used to train AI models.

Organizations that need this data to stay in their own environment can run Copilot for IFC on their own Azure AI resources, or use [Microsoft 365 Copilot in IFC Viewer](microsoft-365-copilot-in-ifc-viewer.md). For details about the data flow, see [Copilot for IFC and data flow](ifc-viewer-excel-security-faq.md#copilot-for-ifc-and-data-flow).

## What is supported

- Common IFC versions, for example IFC2x3 and IFC4.
- Properties and quantities from property sets and quantity sets.
- Reports as CSV files, charts as images, and new IFC and BCF files.
- Views with selected, hidden, isolated, or colored elements.
- Edits to a copy of the model, for example new properties or quantities.

Copilot is made for exploring, checking, and reporting on models. It does not replace an authoring tool for detailed geometry work.

## Other ways to use AI with IFC models

Copilot for IFC is one of three options. You can also work with these assistants:

- Your organization's Microsoft 365 Copilot, for IFC files that you open from SharePoint or OneDrive. See [Use Microsoft 365 Copilot in IFC Viewer](microsoft-365-copilot-in-ifc-viewer.md).
- Your own AI app, such as Claude Desktop, ChatGPT Desktop, or VS Code. See [IFC MCP](ifc-mcp.md).

To compare the options, see [AI assistants for IFC models](ai-assistants-for-ifc.md).

## FAQ

### Do you upload my IFC model to the cloud

No. The IFC files stay in your browser. Only your chat and the analysis results are sent to the AI service.

### Can I use Copilot without BIM or programming knowledge

Yes. Start with a simple question, such as "List all rooms", and refine it step by step. You can stay in plain language the whole time.

### Do I need an account

No. You can use the standard model without signing in. You sign in only to use Pro models.

### Can Copilot edit an IFC file

Yes. Copilot writes the changes to a new IFC file, for example with added quantities or updated properties. Review the new file before you use it in a project.

### Why is an answer wrong or incomplete

The answer depends on the data in the IFC file. If properties or quantities are missing in the export, Copilot can't report them. Ask Copilot to show how it got a result, or expand the steps to check the code and its output.
