# AI-Assisted Development Workshop Starter

A small, dependency-free task tracker for practicing AI-assisted development with GitHub Copilot or other coding assistants.

## Run locally
Open `index.html` in a web browser. No installation or account required.

## Current features
- Add tasks
- Add an optional task category and owner
- Mark tasks complete or incomplete
- Display the completion date for completed tasks
- Delete tasks
- Save tasks locally in the browser
- Filter by All, Active, or Completed

## Workshop exercises
1. Ask your AI assistant to explain how the app works.
2. Ask it to add an **Edit task** feature.
3. Ask it to add a **priority** selector and visual priority labels.
4. Ask it to add a **clear completed** button with confirmation.
5. Ask it to write tests for the task filtering logic.
6. Review changes, test manually, and open a pull request.

## Example prompts
- "Explain this project to a product manager with limited coding experience."
- "Add a priority field to tasks. Preserve existing saved tasks. Explain your changes."
- "Identify edge cases in the task creation workflow and propose tests."
- "Refactor the task filtering logic to make it easier to test without changing behavior."
- "Review this diff for bugs, accessibility problems, and security issues."

## Repository workflow
Create a branch for each feature, commit changes, and open a pull request against `main`.

## Safety
This is a sample project with no backend. Tasks are saved only in your own browser using localStorage. Do not enter company-confidential, patient, or personal information into this public demo or AI prompts.
