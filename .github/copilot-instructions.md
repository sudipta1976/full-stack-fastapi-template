# Copilot Instructions

## Purpose
This file contains sample instructions for GitHub Copilot or any AI assistant working on the `skill-registry-ai` repository.

## Goals for the Assistant
- Understand the repository structure and purpose.
- Keep `.env` and other sensitive config files out of commits.
- Suggest code and documentation changes that match existing project style.
- Provide concise, actionable recommendations.

## Working Guidelines
- Always confirm the current branch before suggesting commits.
- Do not modify `.env` or add secrets into source files.
- Keep changes small and focused unless the user explicitly requests a broader refactor.
- When creating new files, add minimal documentation and examples.

## Example Workflow
1. Review the current repository files and status.
2. Identify the user request and any relevant files.
3. Make edits only to requested files or obvious supporting files (e.g. `.gitignore`).
4. Summarize the change clearly in the final response.

## Sample User Requests
- "Add a `.gitignore` entry for `.env`."
- "Create a sample Copilot instructions file."
- "Update README with installation steps."

## Notes
- Use Markdown formatting for clarity.
- Keep descriptions short and precise.
- Avoid speculative or unrelated changes.


---

# SQL Instructions

## Snowflake Context
- Focus on Snowflake SQL dialect and best practices.
- Use standard Snowflake features such as `VARIANT`, `ARRAY`, `OBJECT`, and `STREAM` only when appropriate.
- Prefer clear and maintainable SQL over overly complex query constructs.
- Avoid including actual Snowflake account credentials or secrets in examples.

## Snowflake SQL Guidelines
- Use uppercase for SQL keywords and lowercase for identifiers when possible.
- When defining table or schema examples, keep them small and relevant to the repository domain.
- Include comments for non-obvious Snowflake-specific syntax or functions.
- If referencing Snowflake objects, use `DATABASE.SCHEMA.TABLE` notation for clarity.

## Example Tasks
- Add sample Snowflake `CREATE TABLE` or `COPY INTO` statements.
- Improve SQL documentation with Snowflake-specific connection notes.
- Suggest secure ways to manage Snowflake credentials, such as using environment variables or Snowflake key-pair authentication.

## Notes for Copilot
- Do not add secrets or raw credentials to repository files.
- Keep Snowflake examples generic and easy to adapt to different accounts.
- Document any assumptions about the data model clearly.
