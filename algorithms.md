---
title: Algorithms and Data Structures | Michael Miller
---

<p style="text-align:center;font-weight:600;"><a href="./">Home</a> &nbsp;|&nbsp; <a href="code-review.html">Code Review</a> &nbsp;|&nbsp; <a href="software-design.html">Software Design and Engineering</a> &nbsp;|&nbsp; <a href="algorithms.html">Algorithms and Data Structures</a> &nbsp;|&nbsp; <a href="databases.html">Databases</a></p>

# Algorithms and Data Structures: ABCU Advising Assistance Program

| Item | Details |
|---|---|
| **Original course** | CS 300: Data Structures and Algorithms: Analysis and Design |
| **Technologies** | C++ |
| **Original code (before enhancement)** | [View original code](https://github.com/michaelmiller5/CS300-Portfolio/tree/main/Original) |
| **Enhanced code** | [View enhanced code](https://github.com/michaelmiller5/CS300-Portfolio/tree/main/Enhanced) |
| **Repository** | [CS300-Portfolio](https://github.com/michaelmiller5/CS300-Portfolio) |
| **Narrative (Word)** | [Download](docs/CS499_Narrative_Algorithms_Miller.docx) |

## Describe the Artifact

The artifact I enhanced is the ABCU Advising Assistance Program, which I created in CS 300: Data Structures and Algorithms: Analysis and Design. It is a C++ console program that helps academic advisors work with the Computer Science course catalog. It loads course data from a CSV file, validates every line, and lets an advisor print an alphanumerically sorted list of all courses or look up a single course with its prerequisites. In Project One of that course, I analyzed the runtime of a vector, a hash table, and a binary search tree for this problem, but the final program I submitted stored everything in a single vector.

## Justify Its Inclusion

I selected this artifact because its weaknesses were entirely algorithmic, which made it the clearest way to show growth in this category. My code review found that every course lookup used a linear search, which is O(n), and that every request for the sorted list copied and re-sorted the entire vector, costing O(n log n) time and O(n) extra memory each time even though the data had not changed. The design also did not match my own Project One analysis. The enhancement replaces the vector with structures chosen for how the program is actually used.

First, I implemented my own hash table for course lookups instead of using a library container. It uses separate chaining with an FNV-1a hash function and grows to the next prime-sized bucket array whenever the load factor would pass 0.75, so lookups are O(1) on average. Second, I implemented an AVL tree, a self-balancing binary search tree, for sorted output. An in-order traversal prints the full course list in O(n) with no sorting at all. I chose AVL over a plain binary search tree on purpose: course files are usually already in order, and inserting sorted keys into a plain binary search tree produces a chain where every operation becomes O(n). AVL rotations keep the height at O(log n) regardless of input order. To avoid storing every course twice, the tree holds pointers to the records in the hash table, and the hash table's buckets are linked lists that move nodes with splice during a resize, so those pointers stay valid. Third, I treated the prerequisites as a graph. A new menu option prints a course's full prerequisite chain in an order a student could actually take the courses, using a post-order depth-first search that produces a topological order in O(V + E). The same kind of search now runs at load time with three visit states to detect circular prerequisites, such as two courses that require each other or a course that requires itself, and rejects those courses along with any course that depends on them.

I also split the original 80-line loadCourses function into separate steps for reading, validating, and checking for cycles, replaced the menu's literal values with named constants, and fixed an inconsistency where user input was uppercased but course numbers from the file were not, so a lowercase course in the file could never be found. Finally, I added a benchmark option that generates 10,000 courses and times the original vector approach against the new structures. In a release build, 10,000 lookups took about 74 milliseconds with the vector and under half a millisecond with the hash table, roughly 200 times faster, and 20 sorted-list requests ran about 10 times faster with the AVL tree. When I inserted all 10,000 courses in already-sorted order, the AVL tree's height was 14, the minimum possible, where a plain binary search tree would have been 10,000 levels deep.

## Reflect on the Process

Building these structures myself taught me much more than using library containers would have. The hardest part was the AVL tree. Each insertion can trigger one of four rebalancing cases, and getting the left-right and right-left cases right meant tracing small examples by hand until the rotations made sense. I tested the tree by inserting thousands of randomly generated courses and checking that the in-order traversal stayed sorted and the height stayed within the AVL bound. Another challenge was memory safety. My first idea was to store courses in the hash table and keep pointers to them in the tree, but I realized that resizing the table could move the records and leave the tree pointing at freed memory. Using linked-list buckets and moving nodes with splice solved this, since a node never changes address once it is created. Cycle detection taught me why a simple visited set is not enough: a course can be visited twice through different paths without a cycle, so the search needs a separate in-progress state to tell a real loop apart from a shared prerequisite. Finally, the benchmark changed how I think about performance claims. Big O told me which design should win, but the measurements showed by how much, and they also showed the trade-off honestly, since building the hash table and tree takes longer than filling a vector. That one-time cost is worth paying for a program that advisors query all day.

## Incorporating Feedback

My instructor's feedback on this enhancement confirmed that the code review gave a clear case for every change, that building my own hash table and choosing an AVL tree because course files usually arrive sorted was the kind of reasoned trade-off outcome 3 asks for, and that the prerequisite graph search adds a feature advisors and students can use. The feedback also highlighted my reflection on memory safety and cycle detection and the benchmark results. No changes were requested, so for the final ePortfolio I published the original and enhanced code side by side with the sample data files, including a deliberately invalid data file that demonstrates the validation, and kept the benchmark built into the program so anyone reviewing it can reproduce the results.

## Course Outcomes

This enhancement meets outcome 3, which I planned for it in Module One. I designed and evaluated a computing solution using algorithmic principles and managed the trade-offs in my design choices: the hash table and the AVL tree together use more memory than a single vector, and the AVL tree adds code complexity, but in exchange lookups drop from O(n) to O(1) on average and sorted output drops from O(n log n) per request to O(n), with a guaranteed O(log n) height. I backed that analysis with measured results instead of relying on theory alone. The enhancement also supports outcome 4 through well-founded techniques such as hashing, balanced trees, graph traversal, and benchmarking, and it touches outcome 5, because rejecting circular and dependent prerequisites keeps invalid data from ever entering the structures. My outcome coverage plan is unchanged: the CS 340 database enhancement in Module Five will cover outcomes 4 and 5 further.

With this enhancement I fully met outcome 3 (algorithmic principles and trade-offs), which I planned for this artifact, and it also supports outcome 4 through well-founded techniques such as hashing, balanced trees, graph traversal, and benchmarking, and outcome 5, because rejecting circular and dependent prerequisites keeps invalid data out of the program's structures. I do not feel any of my planned outcomes for this artifact went unmet.
