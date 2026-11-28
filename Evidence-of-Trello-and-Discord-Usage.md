# 3. Evidence of Trello and Discord Usage

## 3.1 Trello

The team's Trello board, **Apartment Management**, has three members (Tammi, Naziha and Sarwar). It was first used during the SRS phase in October to split the SRS sections between us, and was later extended to track the design, development and final report work.

![Trello board, left side](images/trello-01-board-left.jpg)

**Left side of the board.**

- **Done:** the SRS sections (Purpose, Product Scope, User Classes, Requirements, Constraints and so on), each ticked off when finished. Cards show who worked on them and their due dates in October.
- **UML Use Case Diagram, Use Case Narratives, State Diagrams, DFD Level 0:** one list per design deliverable, with a card for what was produced and where it is in this report.
- **State Diagrams:** the list asks for at least 4 objects. Two are done (bill and maintenance request), and a card tracks the two still needed.

![Trello board, right side](images/trello-02-board-right.jpg)

**Right side of the board.**

- **Development: done:** one card per feature, with its owner, the requirements it covers (FR and NFR numbers) and the GitHub pull requests that merged it. The pull request numbers give the real dates of the work (see [Evidence of Usage of Git](Evidence-of-Usage-of-Git)).
- **Final report:** the report work, marked DONE or IN PROGRESS.
- **To do:** what is still open: publishing the wiki pages, submitting the report, two UI fixes, the requirements not built yet (FR-06, FR-07, FR-24 and bill-deadline notifications in FR-25), and preparing the demo.

**How we used it honestly:** during development most coordination happened in Discord and through GitHub pull requests, so the development cards were added to the board near the end to record that work in one place, using the dates and owners from the Git history. The SRS cards were created and completed during the SRS phase.

## 3.2 Discord

The team's Discord server, **G-10 Apartment MGT**, was our main place for planning and talking about the project.

![Discord: dividing the work](images/discord-01-work-split.png)

**Dividing the work (#general, 7 November 2026).** Tammi listed the five functional modules and seven non-functional requirement groups from the SRS, then divided them by complexity and estimated workload so everyone had a fair share:

- **Tammi:** User and Resident Management; Announcements and Notifications; NFR Security and Privacy.
- **Sarwar:** Billing and Payment Management; Administrative Dashboard and Reporting; NFR Performance and Reliability.
- **Naziha:** Maintenance Management.

This split is the one we followed for the whole project (see [Individual Team Member Contributions](Individual-Team-Member-Contributions)).

**One channel per deliverable.** The left side of the screenshot shows how the server is organised: a text channel for each part of the course work, so discussion and files for each stay in one place:
`#srs`, `#uml-use-case-diagram`, `#use-case-narratives-for-all-use-cases`, `#uml-state-diagram`, `#dfd-level-0`, `#architectural-pattern`, `#coding-standard` and `#source-code-documentation-tool`, plus a voice channel for calls.
