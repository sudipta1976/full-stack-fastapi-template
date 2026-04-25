mode: agent
description: This prompt is used to generate unit tests for Python and SQL-related code changes in the repository.
model: Raptor mini (Preview)
tools: [execute, read, edit, search, web, agent, todo]  


# Write Unit Tests Prompt

## Purpose
This prompt is for generating unit tests for Python and SQL-related code changes in the repository.

## Python Unit Test Prompt
You are writing Python unit tests.

- Identify the Python function or module that needs coverage.
- Write tests for expected behavior and relevant edge cases.
- Use a common Python testing framework such as `pytest` or `unittest`.
- Keep tests clear, concise, and deterministic.
- Do not include external credentials or secrets in test data.

Example guidance:
- "Write `pytest` tests for the Python utility that parses configuration values."
- "Add test cases for valid and invalid input, and ensure error conditions are handled."

## SQL Unit Test Prompt
You are writing tests for SQL logic or database-related SQL queries.

- Identify the SQL query, stored procedure, or data transformation logic.
- Write tests that validate query results against sample data.
- Prefer generic SQL examples that do not rely on proprietary tables or credentials.
- Use Snowflake-specific syntax if the repository targets Snowflake.
- Describe test data and expected output clearly.

Example guidance:
- "Create a test plan for a Snowflake query that transforms account records."
- "Write SQL assertions for expected column values given sample input rows."

## Notes for Copilot
- Focus on unit-level behavior, not full integration tests.
- Use mock objects or sample data when appropriate.
- Keep the prompt focused on the exact Python or SQL artifact under review.
- Mention the framework or database dialect if it matters.
