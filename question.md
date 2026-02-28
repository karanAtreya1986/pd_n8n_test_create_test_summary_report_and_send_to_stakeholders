n8n Flow: Daily Test Execution Summary Reporter
**Problem Statement:**
Build an n8n workflow that runs on a daily schedule, reads test execution results (from a Google Sheet, CSV, or manual input), uses an LLM to generate a human-readable daily test summary, and sends the summary to a specified output (email, Slack, or chat response).

**Context:**
The QA lead needs a daily summary of test execution results to share with stakeholders. Currently, someone manually compiles results from spreadsheets into a report every morning. Automate this with n8n.

**Workflow Requirements:**
1. Use a Schedule Trigger set to run daily at a specific time (e.g., 10:00 AM) OR a Manual Trigger for testing
2. Use a Google Sheets node (or a Code/Set node with sample data) to read test results
3. Pass the data to an LLM with a prompt defining the role as 'QA Lead'
4. Include in the prompt: 'Highlight critical failures, calculate pass rate, identify risky modules, and recommend actions'
5. Output via Respond to Chat node for testing, or connect to an Email/Slack node

**Evaluation Criteria (6 marks):**
- 2 marks for approach (correct node selection and logical flow)
- 2 marks for working flow (successfully processes input and generates output)
- 2 marks for output quality (professional summary with actionable insights)

**Submission:** Build the workflow in n8n, export or screenshot it, push to GitHub, and submit the repository link.