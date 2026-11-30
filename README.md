# Swagger Petstore API Regression

Postman collection v2.1 for the public [Swagger Petstore API](https://petstore3.swagger.io/api/v3/openapi.json). It creates a pet, reads it, updates its name and status, reads it again, deletes it, and verifies that the same ID returns HTTP 404.

## Run in Postman

Import `collections/petstore-collection.json` and run the entire collection in order with Collection Runner. The collection variable `baseUrl` defaults to `https://petstore3.swagger.io/api/v3`. Use a base URL without a trailing slash.

## Run with Newman

From the project root, with Node.js and npm installed:

```sh
npx --yes newman run collections/petstore-collection.json --reporters cli,json --reporter-json-export results/newman.json
```

Run all six requests without `--bail` so cleanup runs even if an earlier assertion fails. An interrupted run can leave a pet behind. If this happens, use the `petId` printed by the run to check that the record belongs to that run, delete it, then verify HTTP 404.

Create generates a new numeric ID and GUID-based data for each run. The first four responses are checked against the OpenAPI `Pet` schema and the values sent. OpenAPI supplies no response body schema for DELETE 200 or GET 404. Those steps assert the documented status and that both requests target the generated ID. If verification still finds this run's pet, the collection retries cleanup and reports any original assertion failure.

Generated output in `results/` and `reports/` is ignored by Git.

## CI reports

The [Newman workflow](https://github.com/adrianakhalina-design/ai-api-testing/actions/workflows/newman.yml)
runs on changes to the collection or workflow on `main`, and can also be started with **Run workflow**.

Each Newman run publishes `newman-report` (JSON) and `newman-html-report` (HTML) as
downloadable artifacts. Unzip the HTML artifact and open `index.html` in a browser.
On `main`, the deploy job publishes the HTML report to
[GitHub Pages](https://adrianakhalina-design.github.io/ai-api-testing/).
The site shows the latest deployed run. Use the run's artifacts for historical reports.

Failed assertions keep the regression job failed. Generated reports are still
uploaded, and the HTML report is deployed from `main` when available. Request
and response headers and bodies are excluded from the public HTML report.

## Weekly Jira gate

GitHub Actions checks Jira every Monday at 21:00 UTC. The gate searches the QA Testing
project on `rdtesting.atlassian.net` and lists matching issue links in the workflow run summary.

```jql
project = SCRUM AND labels = "api-testing" AND status = "Ready for QA" ORDER BY key ASC
```

A scheduled run starts Newman when at least one issue matches. An authenticated empty
result skips Newman and Pages publishing. Missing secrets, failed authentication or
a failed Jira search fail the gate and prevent Newman from starting. Push runs and
manual runs with **jira_gate** unchecked bypass Jira. To test the gate manually,
select **Run workflow** and check **jira_gate**.

Set these repository secrets with GitHub CLI. Enter the Atlassian account email used
to create the API token for `JIRA_EMAIL`, and that account's Atlassian API token for
`JIRA_API_TOKEN`. The account needs Browse Projects access to `SCRUM` and visibility
of the issues. Use a token without scopes for Basic auth against the site URL.

```sh
gh secret set JIRA_EMAIL --repo adrianakhalina-design/ai-api-testing
gh secret set JIRA_API_TOKEN --repo adrianakhalina-design/ai-api-testing
```
