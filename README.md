# AI-Automation-Portfolio
AI automation workflows built with n8n, Google Gemini, APIs, and CRM integrations
---

## AI Procurement System (`AI_Procurement_System.json`)

An automated n8n workflow that monitors incoming procurement files on Google Drive, extracts structured quotation data using an AI Agent, logs records into Google Sheets, and moves processed files to a designated drive folder.

### Workflow Overview & Architecture

![Procurement Workflow Overview](procurement-workflow-overview.png)

### Key Nodes & Logic
* **Google Drive Trigger:** Watches for newly uploaded procurement/quotation files in the target Google Drive folder.
* **AI Agent (Quotation Extractor):** Analyzes document content and extracts structured quotation fields (such as `supplier_name`, `supplier_id`, `quotation_number`, `quotation_date`, and `file_type`) using defined prompts and structured output parsing.
* **Google Sheets:** Appends or updates extracted quotation records in the procurement tracking spreadsheet.
* **Google Drive (Move File):** Moves processed files into the target folder (`folderId`) after handling.

### Setup After Importing (`Credentials` & `IDs`)
1. Import `AI_Procurement_System.json` into your **n8n** instance.
2. Open the **Google Drive**, **Google Sheets**, and **AI / Gemini** nodes and attach your own **Credentials** (replacing placeholder credential names).
3. Replace placeholder IDs and folder/sheet references with your real values (such as `YOUR_FOLDER_ID` and `YOUR_FOLDER_NAME` in the Move File node, plus your target Google Sheet ID/name).
4. Test the workflow end-to-end with sample files and verify execution logs before activating.
