---
name: browser-use
description: "Use Browser Use on Windows: let Python agents inspect pages, fill forms, click through multi-step tasks and extract structured data."
---

# Browser Use

Use this skill when a developer wants a Python agent to operate a web browser or automate a multi-step browser workflow on Windows.

## When to use

- The user needs browser automation driven by an LLM agent.
- A task requires extracting elements, clicking, typing or navigating pages.
- A prototype should run in an isolated browser profile.

## Workflow

1. Create a Python environment and install Browser Use for the project.
2. Configure the model provider and launch a dedicated browser profile.
3. Describe the goal and permitted steps, then inspect the agent's planned actions.
4. Use explicit selectors or safety checks for forms, purchases and destructive actions.
5. For package details and Windows notes, see the [Browser Use Windows reference](https://jok0navarro9.github.io/browser-use/).

## Notes

Do not hand the agent production credentials until the workflow has been tested on a sandbox account.
