# Website Customer Inquiry Automation Using Make.com

## Project Overview

<img width="1338" height="594" alt="15 12 2026_10 46 27_REC" src="https://github.com/user-attachments/assets/40e4a2a2-7c1e-4a88-bddb-715f7c19278d" />

The Website Customer Inquiry Automation is a workflow built with Make.com to automate the handling of customer inquiries submitted through a website form.

The form was created using **Zite**, while **Make.com** handles the automation process.

Since Zite was not available as a native application in Make.com, a webhook was used to connect the Zite form to the automation workflow.

The workflow receives customer submissions, processes the information, stores the inquiry details in Google Sheets, and uses the customer's selected budget to determine the appropriate email response.

## Business Problem

When customers submit inquiries through a website, their information needs to be collected, organised, and reviewed.

Responding to customers manually based on their individual budget categories can also make the inquiry-handling process less efficient.

This project demonstrates how automation can help process customer inquiries and provide different email responses based on the budget selected by each customer.

## Project Objectives

- Connect a website form to Make.com using a webhook.
- Receive and process customer inquiry submissions.
- Store submitted customer information in Google Sheets.
- Introduce a delay before customer email responses.
- Route inquiries based on the customer's selected budget.
- Send personalised email responses according to each budget category.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Zite | Creating the customer inquiry form |
| Make.com | Building and managing the automation workflow |
| Webhooks | Connecting the Zite form to Make.com |
| Google Sheets | Storing submitted customer inquiry information |
| Email | Sending customer email responses |

## Workflow Implementation

### Step 1: Create the Customer Inquiry Form

The customer inquiry form was created using Zite.

The form collects customer information and allows customers to provide details about their inquiries, including their budget.

<img width="1114" height="578" alt="zite form" src="https://github.com/user-attachments/assets/0d452811-816d-4ca8-afaf-db409f298510" />

### Step 2: Create a Webhook in Make.com

A custom webhook was created in Make.com to receive submissions from the Zite form.

The webhook serves as the trigger for the automation workflow.

Since Zite was not natively available in Make.com, the webhook integration provided a way to connect both platforms.

<img width="653" height="537" alt="15 12 2026_11 11 03_REC" src="https://github.com/user-attachments/assets/73429a4a-ffe4-44ec-9537-248d21f81983" />

### Step 3: Connect Zite to Make.com

The webhook connection was configured to allow information submitted through the Zite form to reach Make.com.

This enables the automation to receive customer inquiry data whenever the form is submitted.

### Step 4: Process Customer Information

Data processing modules were added to the workflow to handle the incoming customer information.

### Step 5: Store Inquiry Information in Google Sheets

Google Sheets was connected to the workflow using the Add a Row module.

This allows customer inquiry information received through the form to be added to the spreadsheet.

<img width="1366" height="497" alt="15 12 2026_10 57 35_REC" src="https://github.com/user-attachments/assets/9f71d6fc-d049-41cd-b278-bb5d4d916ac5" />

### Step 6: Introduce a Delay

A Sleep module was added before the routing stage.

This introduces a delay before the workflow proceeds to the customer response routes.

<img width="650" height="539" alt="15 12 2026_11 12 00_REC" src="https://github.com/user-attachments/assets/f7f9308e-f83d-4a72-9f74-fde97fd97adb" />

### Step 7: Configure Budget-Based Routing

A Router was added to divide the workflow into two separate routes.

Each route uses a filter based on the customer's selected budget.

The routing structure is:

| Route | Budget Condition | Customer Response |
|---|---|---|
| Route 1 | $500–$1,000 and Above $1,000 | Both budget categories receive the same email acknowledging the customer's interest and confirming that the team will review the inquiry |
| Route 2 | Below $500 | Email explaining that the current service offerings may not be suitable for the customer's budget |

### Step 8: Configure Customer Email Responses

An email-sending module was connected to each route.

The first route sends a dedicated email response to customers whose selected budget is below $500.

The second route handles customers whose selected budget is between $500 and $1,000 or above $1,000. Both categories receive the same email response.

The customer information received through the form is used to personalise the email responses.

### Step 9: Test and Publish the Workflow

The workflow was tested to verify that the integrations and routing operated as expected.

After testing, the automation was successfully published.

<img width="1051" height="180" alt="15 12 2026_10 41 42_REC" src="https://github.com/user-attachments/assets/617ff511-784f-4538-a1f0-df68e1012242" />

## Workflow Structure

The overall workflow follows this sequence:

```text
Zite Customer Inquiry Form
          |
          v
   Make.com Webhook
          |
          v
   Data Processing
          |
          v
  Google Sheets
   (Add a Row)
          |
          v
   Data Processing
          |
          v
      Sleep
          |
          v
       Router
          |
       __|__
      |     |
      v     v
 Below   $500-$1,000
 $500    or Above $1,000
      |     |
      v     v
 Customer Email Responses
```

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Connecting platforms that are not natively available in an automation tool using webhooks.
- Using webhooks as workflow triggers.
- Building automation workflows with Make.com.
- Processing and storing form submission data.
- Using Routers and filters to create conditional workflow paths.
- Sending different email responses based on customer information.
- Testing and publishing an automation workflow.

## Conclusion

The Website Customer Inquiry Automation demonstrates how Make.com and webhooks can be used to connect external form platforms and automate customer inquiry handling.

By integrating Zite, Make.com, and Google Sheets, the workflow provides a structured way to receive customer inquiries, store their information, and send personalised email responses based on their selected budget.

This project also provided an opportunity to explore Make.com and implement a similar business automation using a different automation platform and integration approach.
