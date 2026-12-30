# AI-Powered PDF Analyzer (n8n)

An n8n workflow that reads a text-based PDF and returns a summary, key points and an answer to your question, using a Google Gemini chat model.

![Workflow](screenshots/workflow.png)

## How it works
Form upload -> Extract text -> Check for readable text -> AI analysis -> Show result

Empty or unreadable files and AI failures show a clear error message.

## Setup
1. In n8n, create a workflow and use **Import from File** with `workflow/Lab01_PDF_Analyzer_workflow.json`.
2. Add your own Gemini API key to the **Google Gemini Chat Model** node.
3. Click **Execute workflow**, upload a PDF and ask a question.

## Example result
![Result](screenshots/result-1.png)

## Folders
- `workflow/` n8n workflow export
- `test-files/` sample and error-case PDFs
- `screenshots/` workflow and results
- `report/` lab report
