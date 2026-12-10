# n8n Lead Enrichment: Apollo + Hunter to Google Sheets

An n8n workflow that builds a B2B lead list for you. You pick an industry and a location, and it finds companies, finds the decision makers at each one, fills in their details, and saves everything to a Google Sheet.

Built and tested by [Xavvi Digital](https://xavvidigital.com).

## What it does

1. **Search Criteria**: you set the industry, location, how many companies, how many leads per company, and the seniority you want.
2. **Apollo, Search Companies**: finds companies that match your industry and location.
3. **Flatten Companies**: keeps only companies with a website domain.
4. **Hunter, Domain Search**: finds staff emails for each company's domain.
5. **Flatten Hunter Leads**: keeps only decision makers (owner, founder, CEO, director, head of, VP and similar titles).
6. **Apollo, Enrich Person**: adds job title, phone, LinkedIn and Facebook links.
7. **Combine Lead Record**: builds one clean row per lead.
8. **Append to Google Sheet**: adds each lead to a `Leads` tab.

Each row has: Company, Domain, Website, Industry, First Name, Last Name, Full Name, Job Title, Email, Email Confidence, Phone, LinkedIn URL, Facebook URL, Date Added.

## Setup

1. In n8n, go to **Workflows**, then **Import from File**, and pick `workflow.json`.
2. Add three credentials in n8n (no keys are stored in this file):
   - **Apollo**: Header Auth, header name `X-Api-Key`, value is your Apollo API key.
   - **Hunter**: Query Auth, parameter name `api_key`, value is your Hunter API key.
   - **Google Sheets**: sign in with your Google account.
3. Make a Google Sheet with a tab named `Leads`, then paste its ID into the **Append to Google Sheet** node (replace `YOUR_GOOGLE_SHEET_ID_HERE`).
4. Change the values in **Search Criteria** and click **Test workflow**.

Note: each run uses Apollo and Hunter credits. Start with small numbers (for example 3 companies, 2 leads each).

## Test results (July 2026)

I ran it end to end and it worked: it pulled companies from Apollo, found work emails in Hunter (most rated 99% confidence), enriched them in Apollo, and wrote the rows to Google Sheets.

The test also showed two things to fix:

- **Industry search matches words, not meaning.** A search for "coaches" returned a bus company, because Apollo matched "coaches" as in buses. Fix idea: search with more specific keywords ("life coach", "business coaching") or add an industry check after the company search.
- **Some saved leads were not decision makers** (for example a payroll specialist). The title filter should be tested again with a bigger run.

## Built with

n8n, Apollo API, Hunter API, Google Sheets, and JavaScript in n8n Code nodes.
