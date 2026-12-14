---
title: Michael Miller | ePortfolio
---

<p style="text-align:center;font-weight:600;"><a href="./">Home</a> &nbsp;|&nbsp; <a href="code-review.html">Code Review</a> &nbsp;|&nbsp; <a href="software-design.html">Software Design and Engineering</a> &nbsp;|&nbsp; <a href="algorithms.html">Algorithms and Data Structures</a> &nbsp;|&nbsp; <a href="databases.html">Databases</a></p>

# Professional Self-Assessment

When I started the Computer Science program at Southern New Hampshire University in September 2025, I already had years of customer-facing technical work behind me, supporting point-of-sale systems at Kinney Drugs and helping families keep care routines, schedules, and records organized as a caregiver. What I did not have was the engineering foundation to build and secure the systems I was supporting. The program gave me that foundation, and this capstone gave me the chance to prove it on real code. Building this ePortfolio showed me where my strengths are: turning messy, real-world requirements into software and data that people can trust, and explaining that work clearly to the people who depend on it. My goal is a role in IT support or data analytics, where that combination of technical depth and clear communication matters every day.

## Collaborating in a Team Environment

Much of my coursework was organized the way professional teams work. In CS 465, Full Stack Development, I built the Travlr Getaways MEAN stack application in a Git repository with my instructor added as a collaborator, kept a separate branch for each module, and followed a written submission process so every change could be reviewed. In this capstone I recorded a code review of my own earlier work, walking a reviewer through existing functionality, problems found against a review checklist, and the planned fixes, which is the same practice teams use to catch defects before code is merged. Outside the classroom, I work remotely as a data analyst intern with a small technology startup, where I own a data project end to end, agree on scope and quality standards with the founder, and deliver work through shared files and progress updates. These experiences taught me that good collaboration depends on readable code, clear commit history, and documentation that lets someone else pick up the work.

## Communicating with Stakeholders

Most of the people I have worked for are not technical, so I have learned to communicate in terms of what they need. In CS 340, I built a dashboard for Grazioso Salvare, a fictional rescue-dog training organization, translating their rescue criteria into database queries and presenting the results as filters, charts, and a map their staff could use without writing a query. In my systems analysis coursework, I gathered requirements for a point-of-sale returns tracking system based on my own experience in retail. Throughout this capstone, I wrote narratives that explain not just what I changed but why, and my instructor noted that my narrative made my thought process easy for others to understand. My customer service and caregiving background reinforces the same skill: listening first, explaining clearly, and confirming that the person on the other end understands the result.

## Data Structures and Algorithms

The program taught me to choose a data structure based on how the data will be used rather than on what is easiest to write. In CS 300, I analyzed vectors, hash tables, and binary search trees for a course advising program. In this capstone I went further and implemented my own hash table and self-balancing AVL tree in C++, added a graph search that prints a course's full prerequisite chain and rejects circular prerequisites, and built a benchmark to measure the results: on 10,000 courses, lookups ran about 200 times faster than the original linear search, and the tree stayed at a height of 14 even with sorted input, where a plain binary search tree would have reached 10,000 levels. I value being able to back up a design decision with both Big O analysis and measured evidence.

## Software Engineering and Databases

Across the program I worked in Java, C++, Python, and JavaScript and practiced the full software lifecycle, from requirements and design through testing and maintenance. CS 320 taught me to write unit tests that prove code meets its requirements, and I applied that throughout this capstone, adding 18 JUnit tests to my Android app and 17 automated tests to my database module. In CS 360 I built an Android inventory application, and in the capstone I restructured it into a layered architecture with ViewModels and repositories so each part has one responsibility and can be tested on its own. On the database side, I have worked with SQLite on Android, MongoDB with Python in CS 340, and MongoDB with Node and Express in CS 465. For the capstone I added indexes designed around the application's real queries, verified them with query plans, and moved filtering, paging, and aggregation from the client to the database server. Outside of coursework, I built a portfolio project that analyzes hospital price transparency files for hospitals in the Syracuse and Rochester area, which taught me how much real-world data work is cleaning, validating, and documenting data before any analysis can be trusted.

## Security

CS 305, Software Security, changed how I review code: I learned to look for how software can be misused, not just whether it works. That mindset drove the most important changes in this capstone. My original Android app stored passwords in plain text, which passed every functional test I ran; I replaced it with salted PBKDF2 password hashing and wrote a migration that protects existing accounts without losing them. My original database module had a check that looked safe but would have allowed a single call with an empty filter to delete every record, and it had credentials written directly in the code. I closed that flaw, moved credentials into environment variables, separated read-only and read/write database accounts following least privilege, and added validation that blocks query injection. I now treat security and input validation as part of design, not something added at the end.

## How the Artifacts Fit Together

The three artifacts that follow each come from a different course and show a different part of my skill set, and together they cover the full path of a modern application: the interface and architecture, the algorithms underneath, and the data it depends on.

1. **[Software Design and Engineering: Android Inventory App (CS 360)](software-design.html).** A Java mobile app enhanced with a layered architecture, secure password hashing with a safe database migration, input validation, and unit tests.

2. **[Algorithms and Data Structures: ABCU Advising Assistance Program (CS 300)](algorithms.html).** A C++ course planner enhanced with a custom hash table, an AVL tree, graph-based prerequisite analysis, and a performance benchmark.

3. **[Databases: Grazioso Salvare Animal Shelter Dashboard (CS 340)](databases.html).** A Python and MongoDB dashboard enhanced with least privilege security, query validation, indexing verified by query plans, server-side paging, and aggregation-based analytics.

The [code review](code-review.html) that opens the portfolio shows each artifact before enhancement and explains the plan for improving it. Each artifact page then provides the original code, the enhanced code, and a narrative describing what I changed, what I learned, and which course outcomes it demonstrates. Together they show that I can review existing code critically, plan improvements, carry them out with sound engineering and security practices, and explain the results to both technical and non-technical audiences.

## Portfolio Contents

| Section | What it shows |
|---|---|
| [Code Review](code-review.html) | Video walkthrough of all three artifacts before enhancement: existing functionality, code analysis, and planned enhancements |
| [Software Design and Engineering](software-design.html) | Android inventory app (Java): layered architecture, salted password hashing, input validation, unit tests |
| [Algorithms and Data Structures](algorithms.html) | C++ course planner: custom hash table, AVL tree, prerequisite graph search, benchmark |
| [Databases](databases.html) | Python and MongoDB dashboard: least privilege, query validation, indexing, aggregation analytics |

**Downloads:** [Professional Self-Assessment (Word)](docs/CS499_Professional_Self_Assessment_Miller.docx)

**Contact:** [LinkedIn](https://www.linkedin.com/in/michael-miller99) | [GitHub](https://github.com/michaelmiller5)
