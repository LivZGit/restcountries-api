Question Title
Fetching and Analyzing Country Data Using a Public REST API

Problem Statement
You are a data analyst at a consulting firm. Your manager has asked you to build a small Python utility that retrieves live country data from a public REST API, parses the JSON response, and produces a brief summary. This task simulates a real-world scenario where data must be programmatically fetched from an external web service and analyzed — no manual downloads or local files involved.

You will use the REST Countries API, a free, openly accessible API that requires no authentication.

Data
API Endpoint: https://restcountries.com/v3.1/all

No API key or sign-up required.
Returns a JSON array where each element is a country object.
Relevant fields: name (→ common), population, region, area.

Tasks
Task 1 — Fetch and Validate the Response
Send a GET request to the endpoint using the requests library inside a try-except block. Print the HTTP status code. If the request is successful (status code 200), print the total number of countries retrieved. If it fails, print a descriptive error message.

Task 2 — Extract and Display Key Fields
Parse the JSON response and extract the following fields for each country: common_name, population, region, and area. Store the results in a Pandas DataFrame and display the first 10 rows.

Task 3 — Summarize the Data
Using the DataFrame from Task 2, answer the following:

Which region has the highest total population?
Which country has the largest area?
Print both answers clearly with labels.
