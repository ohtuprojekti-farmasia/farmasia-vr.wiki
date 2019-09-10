## Introduction

Code reviews play a vital role in our project's development lifecycle. They provide a quality assurance check as well as it enables developers an insight into the whole code base.

This document describes the practices we have decided to adopt when conducting code reviews. These practices are fluid and are guaranteed to change over time as the team learns how to work together. As such, this document describes the current state of the process and should you wish to change it, please discuss with the rest of the team and modify this document.

## Code review pairs

Listed below are the current code review pairs:

- Reko & Veikka
- Kukkis & Eetu
- Daniel & Heidi

These pairs will rotate and new pairs are formed during sprint planning. Your task as a developer is to review your partners code, and give (constructive) feedback as is usual during code reviews. They in turn will comment on your code.


## Code review in practice

Due to the nature of our workflow, code reviews are performed after a commit has been pushed to the `dev` branch. This means that you should request a code review from your partner **before** you mark a task as done (see our [Definition of Done](https://github.com/ohtuprojekti-farmasia/farmasia-vr/blob/master/Docs/DefinitionOfDone.md)).

Each pair is self-organized, meaning that you will perform and request code reviews solemly within your pair. You are responsible that the code reviews happen. How you communicate with your partner is up to you, but you can for example use the team's chat app Slack and its DM features.

A few guidelnes to a successful code review:

- Review fewer than 300 lines of code at a time
- Take your time
- Be specific about your improvement ideas
- Foster a positive code review culture
  - See each bug as an opportunity to learn something new
  - Use constructive criticism
  - Do not evaluate team members based on the number of defects found during code review

Github commit diff view can easily be used for code review purposes. It shows the changes in red and green and allows for commenting.