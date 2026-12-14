---
title: Code Review | Michael Miller
---

<p style="text-align:center;font-weight:600;"><a href="./">Home</a> &nbsp;|&nbsp; <a href="code-review.html">Code Review</a> &nbsp;|&nbsp; <a href="software-design.html">Software Design and Engineering</a> &nbsp;|&nbsp; <a href="algorithms.html">Algorithms and Data Structures</a> &nbsp;|&nbsp; <a href="databases.html">Databases</a></p>

# Code Review

Before enhancing any code, I recorded an informal code review of all three artifacts, aimed at a peer or manager. For each artifact the video covers:

- **Existing functionality:** a walkthrough of what the code does, running the program where possible.
- **Code analysis:** problems found using the CS 499 code review checklist (structure, documentation, variables, arithmetic operations, loops and branches, and defensive programming), including security, efficiency, and testing gaps.
- **Planned enhancements:** the improvements that address each finding, the skills they demonstrate, and how they align with the five course outcomes.

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5em 0;">
<iframe src="https://www.youtube-nocookie.com/embed/SdkUDs4riWg" title="CS 499 Code Review, Michael Miller" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;" allowfullscreen></iframe>
</div>

If the video does not load above, watch it on YouTube: [CS 499 Code Review, Michael Miller](https://youtu.be/SdkUDs4riWg)

## Artifacts Reviewed

| Category | Artifact | Key findings |
|---|---|---|
| Software Design and Engineering | [Android Inventory App (CS 360)](software-design.html) | Plain text passwords, screens calling the database directly, unhandled input that crashed the app, a destructive database upgrade |
| Algorithms and Data Structures | [ABCU Advising Assistance Program (CS 300)](algorithms.html) | O(n) linear lookups, a full re-sort on every list request, no detection of circular prerequisites |
| Databases | [Grazioso Salvare Dashboard (CS 340)](databases.html) | Hardcoded credentials, no indexes, unvalidated queries, a delete method that could wipe the collection |
