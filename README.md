# Kem's Homepage

<html lang="en">
<head>
  <meta charset="utf-8">
</head>
<body>
<h1>Software Design</h1>
This artifact is an interactive 3D scene built in OpenGL for my CS 330: Computational Graphics and Visualization course, replicating my personal desk setup—complete with a wood-textured desk, closed laptop, wireless mouse, and an Owala water bottle. Constructed from geometric primitives like boxes, cylinders, and cones, the scene uses surface texturing and a keyboard-and-mouse-controlled virtual camera to let users navigate the space. I included this project in my ePortfolio to demonstrate my foundational proficiency in 3D modeling, spatial transformations, texture mapping, and interactive camera systems. While the original version successfully met course requirements, it relied heavily on rigid, hard-coded transformations and lacked realistic lighting and high-resolution textures, making it difficult to scale and visually flat.

To elevate the artifact to an industry-standard level, I'm replacing hard-coded transformations with modular code, upgrading texture resolutions, implementing realistic lighting and shadows, and refining camera navigation and starting perspectives. Shifting my focus from low-level OpenGL boilerplate to higher-level visual design and user interaction has been a rewarding challenge, teaching me how to balance technical execution with creative presentation. By mastering new graphics toolsets and structuring the codebase for future adaptability, I strengthened both my computational graphics skills and my broader software engineering growth, resulting in a far more polished, immersive ePortfolio showcase.

* **Source Code & Release:** [View Enhancement 1 Release (CS 330 OpenGL Scene)](https://github.com/kemchan28/kemchan28.github.io/releases/tag/<your-enhancement-1-tag>)

<h1>Algorithms & Data Structures</h1>
For my CS 499 Algorithms and Data Structures enhancement, I redesigned the core service layer of my CS 320 Java application (ContactService, AppointmentService, and TaskService) to eliminate inefficient 
𝑂(𝑛)
O(n) linear scans across unindexed collections. Rather than relying on basic lists, I paired 
𝑂(1)
O(1) ID-indexed HashMap storage with specialized data structures tailored to each service's primary access pattern. Specifically, I built a custom PrefixTrie with recursive pruning for 
𝑂(𝑘+𝑚)
O(k+m) contact prefix searches, synchronized a Red-Black tree (TreeMap) for 
𝑂(log 𝑛)
O(logn) interval conflict detection and chronological range queries in appointments, and combined a binary min-heap PriorityQueue with ArrayDeque command stacks to support 
𝑂(log 𝑛)
O(logn) priority task scheduling and 
𝑂(1)
O(1) undo/redo state history.

Developing these enhancements required balancing asymptotic runtime gains against memory overhead and structural synchronization constraints, directly aligning with my capstone goal of applying computer science theory to build scalable computing solutions. Keeping dual indexes synchronized during mutations—such as pruning stale trie branches without breaking shared first/last names or maintaining heap and map invariants during undo/redo transitions—sharpened my ability to manage state complexity and edge cases. To empirically verify the reliability of these algorithmic upgrades, I expanded the JUnit 5 test suite to cover boundary conditions like multi-slot rescheduling and prefix collisions, achieving 97.4% model coverage and 91.1% overall project coverage while transforming a basic CRUD backend into a scalable, high-performance service layer.

* **Source Code & Release:** [View Enhancement 2 Release (CS 320 Java Services)](https://github.com/kemchan28/kemchan28.github.io/releases/tag/<your-enhancement-2-tag>)

<h1>Databases</h1> 
For my CS 499 Databases enhancement, I upgraded the data layer of my CS 340 Grazioso Salvare Animal Rescue Dashboard—a full-stack Python, Plotly Dash, and MongoDB web application built to filter and visualize Austin Animal Center data for search-and-rescue candidate dogs. While the original version handled basic CRUD operations, it treated MongoDB as a flat repository and relied on client-side Pandas processing for filtering and aggregation. To transform this into a scalable, production-grade database architecture, I implemented three integrated enhancements: collection-level $jsonSchema validation paired with Python query sanitization to enforce data integrity and prevent NoSQL injection; compound ESR (Equality, Sort, Range) and 2dsphere geospatial indexes to eliminate full collection scans; and native server-side MongoDB aggregation pipelines to replace heavy client-side Pandas analytics with lightweight, pre-aggregated JSON payloads.

Approaching this project with a database engineering mindset taught me how significantly performance, security, and scalability improve when computational responsibilities are pushed down into the database engine itself. Designing an optimal compound index order that supported multiple rescue-filter presets without redundancy—while auditing legacy records to comply with strict schema rules—challenged me to carefully evaluate space-time trade-offs and validate query plans using .explain(). Directly aligning with my capstone outcomes in algorithmic design, industry-standard computing practices, and security-first architecture, these upgrades turned a basic CRUD prototype into an efficient, secure, and responsive data-driven application.

* **Source Code & Release:** [View Enhancement 3 Release (CS 340 Databases)](https://github.com/kemchan28/kemchan28.github.io/releases/tag/<your-enhancement-3-tag>)

</body>
</html>
