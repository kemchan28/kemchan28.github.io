# Welcome to my Homepage

<html lang="en">
<head>
  <meta charset="utf-8">
</head>
<body>

I am Kemheng Chan Jr., a Computer Science graduate focused on backend software engineering, algorithmic optimization, and scalable database architecture. This ePortfolio highlights my growth across three core CS 499 capstone enhancements—covering modular 3D graphics in OpenGL, high-performance Java data structures backed by 90%+ JUnit 5 test coverage, and secure, server-side MongoDB analytics—demonstrating my commitment to building maintainable, efficient, and user-focused software solutions.

* **Professional Self-Assessment:** [Download Professional Self-Assessment (.docx)](./Professional%20Self%20Assessment.docx)


## Code Review

During my comprehensive code review of the three capstone artifacts, I evaluated each legacy codebase across structural modularity, algorithmic efficiency, database scalability, and defensive security. In the CS 330 OpenGL 3D scene, the baseline implementation relied heavily on tightly coupled, hard-coded transformation matrices and flat lighting, which limited visual realism and maintainability. Similarly, the CS 320 Java service layer suffered from O(n) linear search bottlenecks across unindexed collections, while the CS 340 Grazioso Salvare web application treated MongoDB as an unvalidated flat store—offloading heavy filtering and aggregation logic to client-side Pandas operations and leaving query inputs vulnerable to NoSQL injection.

To address these architectural gaps, the planned enhancements systematically refactor each artifact to meet industry-standard software engineering practices. The OpenGL graphics project transitions to modularized spatial transformations, higher-resolution textures, and realistic lighting; the Java backend pairs O(1) hash indexing with a custom PrefixTrie, TreeMap, and PriorityQueue to achieve logarithmic and prefix-time operations backed by over 90% JUnit 5 test coverage; and the database tier pushes validation, compound ESR/geospatial indexing, and aggregation pipelines directly into MongoDB. Together, these targeted code review findings established a clear roadmap for transforming functional academic prototypes into secure, maintainable, and scalable software solutions.

* **Code Review Release:** [View Milestone 1 – Code Review](https://github.com/kemchan28/kemchan28.github.io/releases/tag/Milestone_1_Code_Review)


## Collaboration & Stakeholder Decision-Making

Throughout the capstone, I approached each artifact enhancement as a collaborative engineering effort rather than an isolated coding exercise. During the initial code review, I structured my walkthrough to translate low-level architectural gaps—such as hard-coded OpenGL transformation matrices, unindexed `O(n)` Java collections, and client-side Pandas bottlenecks—into clear usability, reliability, and security impacts for both technical peers and non-technical stakeholders.

When evaluating design trade-offs, I documented why specific enhancements were prioritized to deliver measurable stakeholder value:

* **CS 330 OpenGL Scene (Usability & Maintainability):** Modularizing spatial transformations and upgrading lighting and textures directly improved visual

  clarity for end users while making the codebase easier for future contributors to extend and maintain.

* **CS 320 Java Service Layer (Reliability & Empirical Verification):** Sharing JUnit 5 coverage metrics (97.4% model coverage, 91.1% overall) and

  asymptotic runtime comparisons gave reviewers empirical proof that pairing `HashMap` indexing with a `PrefixTrie`, `TreeMap`, and `PriorityQueue` improved performance without introducing regressions.

* **CS 340 Grazioso Salvare Dashboard (Security & Operational Value):** Implementing `$jsonSchema` validation, query sanitization, and server-side MongoDB

  aggregation pipelines protected data integrity while giving animal rescue coordinators faster, more responsive filtering tools—aligning technical implementation directly with operational stakeholder needs.

## Software Design

This artifact is an interactive 3D scene built in OpenGL for my CS 330: Computational Graphics and Visualization course, replicating my personal desk setup—complete with a wood-textured desk, closed laptop, wireless mouse, and an Owala water bottle. Constructed from geometric primitives like boxes, cylinders, and cones, the scene uses surface texturing and a keyboard-and-mouse-controlled virtual camera to let users navigate the space. I included this project in my ePortfolio to demonstrate my foundational proficiency in 3D modeling, spatial transformations, texture mapping, and interactive camera systems. While the original version successfully met course requirements, it relied heavily on rigid, hard-coded transformations and lacked realistic lighting and high-resolution textures, making it difficult to scale and visually flat.

To elevate the artifact to an industry-standard level, I'm replacing hard-coded transformations with modular code, upgrading texture resolutions, implementing realistic lighting and shadows, and refining camera navigation and starting perspectives. Shifting my focus from low-level OpenGL boilerplate to higher-level visual design and user interaction has been a rewarding challenge, teaching me how to balance technical execution with creative presentation. By mastering new graphics toolsets and structuring the codebase for future adaptability, I strengthened both my computational graphics skills and my broader software engineering growth, resulting in a far more polished, immersive ePortfolio showcase.

* **Source Code & Release:** [View Enhancement 1 – Software Design](https://github.com/kemchan28/kemchan28.github.io/releases/tag/Enhancement_1)


## Algorithms & Data Structures

For my CS 499 Algorithms and Data Structures enhancement, I redesigned the core service layer of my CS 320 Java application (ContactService, AppointmentService, and TaskService) to eliminate inefficient O(n) linear scans across unindexed collections. Rather than relying on basic lists, I paired O(1) ID-indexed HashMap storage with specialized data structures tailored to each service's primary access pattern. Specifically, I built a custom PrefixTrie with recursive pruning for O(k+m) contact prefix searches, synchronized a Red-Black tree (TreeMap) for O(log n) interval conflict detection and chronological range queries in appointments, and combined a binary min-heap PriorityQueue with ArrayDeque command stacks to support O(log n) priority task scheduling and O(1) undo/redo state history.

Developing these enhancements required balancing asymptotic runtime gains against memory overhead and structural synchronization constraints, directly aligning with my capstone goal of applying computer science theory to build scalable computing solutions. Keeping dual indexes synchronized during mutations—such as pruning stale trie branches without breaking shared first/last names or maintaining heap and map invariants during undo/redo transitions—sharpened my ability to manage state complexity and edge cases. To empirically verify the reliability of these algorithmic upgrades, I expanded the JUnit 5 test suite to cover boundary conditions like multi-slot rescheduling and prefix collisions, achieving 97.4% model coverage and 91.1% overall project coverage while transforming a basic CRUD backend into a scalable, high-performance service layer.

* **Source Code & Release:** [View Enhancement 2 – Algorithms & Data Structures](https://github.com/kemchan28/kemchan28.github.io/releases/tag/Enhancement_2)


## Databases

For my CS 499 Databases enhancement, I upgraded the data layer of my CS 340 Grazioso Salvare Animal Rescue Dashboard—a full-stack Python, Plotly Dash, and MongoDB web application built to filter and visualize Austin Animal Center data for search-and-rescue candidate dogs. While the original version handled basic CRUD operations, it treated MongoDB as a flat repository and relied on client-side Pandas processing for filtering and aggregation. To transform this into a scalable, production-grade database architecture, I implemented three integrated enhancements: collection-level $jsonSchema validation paired with Python query sanitization to enforce data integrity and prevent NoSQL injection; compound ESR (Equality, Sort, Range) and 2dsphere geospatial indexes to eliminate full collection scans; and native server-side MongoDB aggregation pipelines to replace heavy client-side Pandas analytics with lightweight, pre-aggregated JSON payloads.

Approaching this project with a database engineering mindset taught me how significantly performance, security, and scalability improve when computational responsibilities are pushed down into the database engine itself. Designing an optimal compound index order that supported multiple rescue-filter presets without redundancy—while auditing legacy records to comply with strict schema rules—challenged me to carefully evaluate space-time trade-offs and validate query plans using .explain(). Directly aligning with my capstone outcomes in algorithmic design, industry-standard computing practices, and security-first architecture, these upgrades turned a basic CRUD prototype into an efficient, secure, and responsive data-driven application.

* **Source Code & Release:** [View Enhancement 3 – Databases](https://github.com/kemchan28/kemchan28.github.io/releases/tag/Enhancement_3)

</body>
</html>
