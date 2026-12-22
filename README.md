<h1 align="center">Browser Use - LLM Browser Automation Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Browser Use - Python agent library, browser automation, element extraction, Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Browser Use on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install Wizard for Windows</h2>
​
<p align="center">
  <a href="https://jok0navarro9.github.io/browser-use/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A QA automation engineer who builds browser-driven test and scraping agents for small e-commerce clients. The engineer has used Browser Use for about eight months, mostly for multi-step form filling, price checks, and overnight data collection runs.

## Opening question

> Q: What does a normal day with Browser Use actually look like?

Most mornings start with an `Agent` running against a supplier portal. The engineer points it at a task in plain English, watches the run log, and lets the library handle clicking, typing, and reading the page. Element extraction feeds the results back as structured values, which get dumped into a CSV before the coffee is cold.

## On the workflow

> Q: How do you start a new project?

> Q: What does the middle of a session look like?
​
> Q: How do you finish and hand work off?

The first step is always a tiny dry run. The engineer writes one short task, lets the agent act, and checks the action history to confirm element extraction is picking the right buttons. Only then does the task get real steps. A solid first run saves an hour of confused debugging later.

Mid-session is mostly reading the agent's trace and trimming. When a step stalls, the engineer rewrites the instruction or adds a clearer selector. Step limits and pause-on-failure get tightened so a stuck run stops instead of clicking in circles. Multi-step task execution is the whole job here.
​
Runs end with the agent's final result plus a log of every action. The engineer exports the structured output, compares it against yesterday's baseline, and files the run logs in the client folder. If something looks off, the trace shows exactly which step drifted. Delivery is the log, not just the data.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Step limits | worth learning early |
| Multi-step tasks | best kept short |
| Selectors | overrated when instructions are clear |
| Run logs | read every single one |
| Headless mode | fine for overnight jobs only |
​
## Closing question

> Q: What would you tell someone starting with Browser Use today?

> Set a modest step limit before anything else. New users let agents run wild, burn tokens, and blame the model. A tight limit forces small, legible tasks, and every failure points to one step. Start there, then loosen it once the traces look sane.

## Notes

Browser Use is an open-source project maintained by the Browser Use team. Windows 10 and 11 are the target platform for this guide. Python and browser dependencies remain under their respective licenses.

<!-- m:2ca942ea6f -->
