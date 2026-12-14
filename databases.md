---
title: Databases | Michael Miller
---

<p style="text-align:center;font-weight:600;"><a href="./">Home</a> &nbsp;|&nbsp; <a href="code-review.html">Code Review</a> &nbsp;|&nbsp; <a href="software-design.html">Software Design and Engineering</a> &nbsp;|&nbsp; <a href="algorithms.html">Algorithms and Data Structures</a> &nbsp;|&nbsp; <a href="databases.html">Databases</a></p>

# Databases: Grazioso Salvare Animal Shelter Dashboard

| Item | Details |
|---|---|
| **Original course** | CS 340: Client/Server Development |
| **Technologies** | Python, MongoDB, Dash, pytest |
| **Original code (before enhancement)** | [View original code](https://github.com/michaelmiller5/CS340-Portfolio/tree/main/Original) |
| **Enhanced code** | [View enhanced code](https://github.com/michaelmiller5/CS340-Portfolio/tree/main/Enhanced) |
| **Repository** | [CS340-Portfolio](https://github.com/michaelmiller5/CS340-Portfolio) |
| **Narrative (Word)** | [Download](docs/CS499_Narrative_Databases_Miller.docx) |

## Describe the Artifact

The artifact I enhanced is the Grazioso Salvare animal shelter dashboard, which I created in CS 340: Client/Server Development. It has two parts: a Python CRUD module, the AnimalShelter class, which uses PyMongo to create, read, update, and delete documents in the animals collection of the aac MongoDB database, and an interactive Dash dashboard. The dashboard lets the client filter about 10,000 Austin Animal Center records by rescue type (water, mountain or wilderness, and disaster or individual tracking) and shows the results in a data table, a breed pie chart, and a map of the selected animal's location.

## Justify Its Inclusion

I selected this artifact because the entire application is built around a database, and because it is the project most closely related to the data analytics work I want to do. My code review found problems in three areas: security, performance, and how much work was pushed to the client instead of the database. The enhancement addresses each one.

Security was the most important area. The original dashboard had the database username and password written directly in the code, and it connected with an account that could also write and delete data even though the dashboard only reads. I moved all credentials and connection settings into environment variables loaded from a local .env file that is excluded from version control, and I wrote a setup script that creates two accounts following least privilege: a read-only account that the dashboard now uses, and a read/write account for administrative work. The CRUD module also had a dangerous flaw: its only check was whether an argument was None, so calling delete with an empty filter passed the check and would have deleted every document in the collection. Update and delete now refuse an empty filter. Every query, update, and aggregation pipeline is also validated against an allow-list of known fields, operators, and stages before it reaches MongoDB, which blocks operator injection such as $where (which runs JavaScript on the server) and pipeline stages that write data, such as $out. Finally, the connection now uses a five-second timeout and reports specific error types through logging instead of print statements.

For performance, the original collection had no indexes, so every rescue filter scanned the whole collection, and the Reset view loaded all 10,000 documents into pandas at once. I added a compound index on breed, sex, and age in weeks, ordered with the equality fields first and the range field last, which is the order MongoDB can use most efficiently. The setup script uses explain() to record each rescue query's plan before and after the index and saves the results to a report: before the index, each filter examined every document in the collection with a collection scan, and after it, MongoDB used an index scan and examined only the documents that matched. I also replaced the client-side table with server-side paging and sorting, so the dashboard requests only the ten rows on screen using skip and limit, and projections exclude the _id field at the database instead of dropping it in pandas.

For analytics, I added an aggregate method and three aggregation pipelines. The pie chart's breed counts are now calculated by MongoDB with $match and $group instead of counted in pandas, and a new analytics panel shows outcome types and average age by breed for the selected rescue type, which gives Grazioso Salvare information they could not see before. I also moved the three rescue filters into a single configuration file so each is defined once, fixed the map to read coordinates and names by column name instead of fixed positions such as column 13, loaded the logo safely, moved the dashboard from the deprecated JupyterDash package to a standard Dash application, and added 17 unit tests that run against an in-memory database and cover validation, injection attempts, the empty-filter protection, paging, and the aggregation results.

## Reflect on the Process

This enhancement changed how I think about database applications. In the original version I treated the database as a place to fetch everything from and did the real work in pandas, but most of what the dashboard needs, such as filtering, counting, sorting, and averaging, is work the database is built to do more efficiently. Moving that work to MongoDB made the dashboard faster and the code simpler. The most valuable lesson was about security. The empty-filter problem in delete looked harmless because the method did check its input, but the check only caught None, not an empty dictionary, and that difference could have erased all of the client's data. It taught me to think about how code can be misused, not just how it is supposed to be used. One challenge was designing the query validation so it blocked dangerous input without breaking the rescue filters, which I solved by building the allow-list from the fields and operators the application actually uses and writing tests for both the valid filters and known injection attempts. Another challenge was proving that the index helped rather than assuming it, which is why I used explain() and compared a forced collection scan against the indexed plan. I also learned that creating database accounts with roles is only part of least privilege, because MongoDB must also have access control turned on for those roles to be enforced, so the setup script checks for that and explains how to enable it.

## Incorporating Feedback

My instructor's feedback on this enhancement marked all five course outcomes as met. No changes were requested, so for the final ePortfolio I focused on making the work easy to verify and reproduce: I published the original and enhanced code side by side, included an example settings file so no real credentials are ever stored in the repository, and documented the order for setting up the accounts and indexes, running the dashboard, and running the unit tests.

## Course Outcomes

This enhancement meets the outcomes I planned for it in Module One. For outcome 4, I used well-founded database techniques, including index design based on query patterns, query plan analysis with explain(), server-side paging and projection, and aggregation pipelines, to make the dashboard faster and more useful. For outcome 5, I applied a security mindset by removing hardcoded credentials, separating read-only and read/write access, validating every query against an allow-list to prevent injection, and closing the flaw that would have let an empty filter delete or overwrite the whole collection. The analytics panel also supports outcome 2, because it presents data in a form Grazioso Salvare's non-technical staff can use to make decisions. With this enhancement, all three categories are complete, and my outcome coverage plan is unchanged: the final ePortfolio, code review, and professional self-assessment will tie the outcomes together.

With this enhancement I fully met outcome 4 (well-founded techniques, skills, and tools) and outcome 5 (security mindset), which I planned for this artifact, and my instructor's feedback marked all five outcomes as met. The analytics panel supports outcome 2 by presenting data in a form non-technical staff can use, and outcome 1 is supported by the documented setup and automated tests that let another developer run and verify the work. I do not feel any of my planned outcomes for this artifact went unmet.
