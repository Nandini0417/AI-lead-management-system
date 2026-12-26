# AI Lead Management System using n8n and Google Gemini

## Project Overview

An AI-powered lead management workflow built using **n8n** and **Google Gemini**. It automatically receives customer enquiries, analyzes their requirements, classifies leads based on buying intent, stores the results in Google Sheets, and sends email notifications through Gmail.

The goal is to simplify the initial lead qualification process and reduce manual work.

## Tools & Technologies

- **n8n:** Workflow automation
- **Google Gemini:** AI-powered lead analysis
- **Webhook:** Receives customer information
- **Google Sheets:** Stores lead details and AI analysis
- **Gmail:** Sends lead notifications

## Workflow Overview

![AI Lead Management Workflow](workflow-screenshot.png)

## Workflow Architecture

The automation follows these steps:

1. **Webhook:** Receives customer details such as name, email, requirement, and budget.
2. **Basic LLM Chain:** Sends customer information to the AI model for analysis.
3. **Google Gemini Model:** Analyzes the enquiry and classifies the lead.
4. **Google Sheets:** Stores customer details and AI-generated analysis.
5. **Gmail:** Sends an email notification containing the lead information and AI analysis.

## Lead Classification

The AI classifies incoming leads into three categories:

| Category | Description |
|---|---|
| HOT | Customer expresses urgency or clear intent to purchase. |
| WARM | Customer has a specific requirement and budget but no immediate buying urgency. |
| COLD | Customer is exploring or has no clear requirement or buying intention. |

## Test Cases

The workflow was tested with three different customer scenarios.

| Customer | Requirement | Expected Classification | Result |
|---|---|---|---|
| Priya Sharma | Urgent AI automation requirement | HOT | Passed |
| Rahul Sharma | AI chatbot requirement with budget | WARM | Passed |
| Arjun Kumar | Exploring AI automation | COLD | Passed |

All three test scenarios produced the expected classifications.

## Key Features

- Automated customer enquiry collection.
- AI-based lead qualification.
- HOT, WARM, and COLD categorization.
- Automatic Google Sheets data storage.
- Gmail notification automation.
- Low-code workflow implementation.

## What I Learned

- Building webhook-based automation workflows.
- Integrating Google Gemini with n8n.
- Using AI to analyze structured customer information.
- Connecting Google Sheets and Gmail with n8n.
- Working with expressions and dynamic data mapping.
- Testing and troubleshooting automation workflows.

## Future Improvements

- Add a chatbot to collect customer enquiries.
- Introduce automatic lead assignment.
- Generate lead performance reports.
- Improve lead qualification using additional customer information.

## Conclusion

This project demonstrates how AI and workflow automation can simplify lead management by combining customer data collection, AI analysis, spreadsheet integration, and email notifications in a single automated workflow.

**Built with n8n, Google Gemini, Google Sheets, and Gmail.**
