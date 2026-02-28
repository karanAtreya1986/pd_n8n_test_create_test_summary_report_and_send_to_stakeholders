Workflow generated
I've created your Daily Test Execution Summary Reporter workflow! Here's what it does:

The workflow runs automatically every day at 10:00 AM (or can be triggered manually for testing). It reads test execution results from your Google Sheet, sends them to an AI Agent configured as a QA Lead, and delivers a comprehensive summary through multiple channels—Gmail, Slack, and webhook response.

How it works:

Schedule Trigger runs daily at 10 AM, or use Manual Trigger for testing
Google Sheets node fetches your test results
Aggregate node combines all test data into a single item
AI Agent (GPT-4o-mini) analyzes the results as a QA Lead, highlighting critical failures, calculating pass rates, identifying risky modules, and recommending actions
Three output options: Gmail for email reports, Slack for team notifications, and webhook response for testing
Setup Required:

Google Sheets node: Connect your Google credentials and select the spreadsheet containing your test results

Send Email Report node: Add the stakeholder email address who should receive the daily summary

Send Slack Report node: Select the Slack channel where the summary should be posted

AI Agent node: Connect your OpenAI credentials to enable the AI analysis

The workflow is designed to generate one comprehensive summary rather than analyzing each test individually, giving you a complete daily overview in a single report.

Let me know if you'd like to adjust the schedule time, modify the AI prompt, or change any of the output channels!

Complete these steps before executing your workflow

Add missing credentials:Send Email Report and Send Slack Report

Read Test Results: Parameter "Document" is required

Read Test Results: Parameter "Sheet" is required

Send Email Report: Update "stakeholder_email" parameter

Send Slack Report: Update "slack_channel" parameter