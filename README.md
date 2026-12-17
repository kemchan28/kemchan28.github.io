<h2>Welcome to my Homepage</h2>

<p>I am Kemheng Chan Jr., a Computer Science graduate focused on backend software engineering, algorithmic optimization, and scalable database architecture. This ePortfolio highlights my growth across three core CS 499 capstone enhancements—covering modular 3D graphics in OpenGL, high-performance Java data structures backed by 90%+ JUnit 5 test coverage, and secure, server-side MongoDB analytics—demonstrating my commitment to building maintainable, efficient, and user-focused software solutions.</p>

<ul>
  <li><strong>Professional Self-Assessment:</strong> <a href="./Professional%20Self%20Assessment.docx">Download Professional Self-Assessment (.docx)</a></li>
</ul>

<h2>Code Review</h2>

<p>During my comprehensive code review of the three capstone artifacts, I evaluated each legacy codebase across structural modularity, algorithmic efficiency, database scalability, and defensive security. In the CS 330 OpenGL 3D scene, the baseline implementation relied heavily on tightly coupled, hard-coded transformation matrices and flat lighting, which limited visual realism and maintainability. Similarly, the CS 320 Java service layer suffered from <code>O(n)</code> linear search bottlenecks across unindexed collections, while the CS 340 Grazioso Salvare web application treated MongoDB as an unvalidated flat store—offloading heavy filtering and aggregation logic to client-side Pandas operations and leaving query inputs vulnerable to NoSQL injection.</p>

<p>To address these architectural gaps, the planned enhancements systematically refactor each artifact to meet industry-standard software engineering practices. The OpenGL graphics project transitions to modularized spatial transformations, higher-resolution textures, and realistic lighting; the Java backend pairs <code>O(1)</code> hash indexing with a custom <code>PrefixTrie</code>, <code>TreeMap</code>, and <code>PriorityQueue</code> to achieve logarithmic and prefix-time operations backed by over 90% JUnit 5 test coverage; and the database tier pushes validation, compound ESR/geospatial indexing, and aggregation pipelines directly into MongoDB. Together, these targeted code review findings established a clear roadmap for transforming functional academic prototypes into secure, maintainable, and scalable software solutions.</p>

<ul>
  <li><strong>Code Review Release:</strong> <a href="https://github.com/kemchan28/kemchan28.github.io/releases/tag/Milestone_1_Code_Review">View Milestone 1 – Code Review</a></li>
</ul>

<h2>Collaboration &amp; Stakeholder Decision-Making</h2>

<p>Throughout the capstone, I approached each artifact enhancement as a collaborative engineering effort rather than an isolated coding exercise. During the initial code review, I structured my walkthrough to translate low-level architectural gaps—such as hard-coded OpenGL transformation matrices, unindexed <code>O(n)</code> Java collections, and client-side Pandas bottlenecks—into clear usability, reliability, and security impacts for both technical peers and non-technical stakeholders.</p>

<p>When evaluating design trade-offs, I documented why specific enhancements were prioritized to deliver measurable stakeholder value:</p>

<ul>
  <li><strong>CS 330 OpenGL Scene (Usability &amp; Maintainability):</strong> Modularizing spatial transformations and upgrading lighting and textures directly improved visual clarity for end users while making the codebase easier for future contributors to extend and maintain.</li>
  <li><strong>CS 320 Java Service Layer (Reliability &amp; Empirical Verification):</strong> Sharing JUnit 5 coverage metrics (97.4% model coverage, 91.1% overall) and asymptotic runtime comparisons gave reviewers empirical proof that pairing <code>HashMap</code> indexing with a <code>PrefixTrie</code>, <code>TreeMap</code>, and <code>PriorityQueue</code> improved performance without introducing regressions.</li>
  <li><strong>CS 340 Grazioso Salvare Dashboard (Security &amp; Operational Value):</strong> Implementing <code>$jsonSchema</code> validation, query sanitization, and server-side MongoDB aggregation pipelines protected data integrity while giving animal rescue coordinators faster, more responsive filtering tools—aligning technical implementation directly with operational stakeholder needs.</li>
</ul>

<h2>Software Design</h2>

<p>This artifact is an interactive 3D scene built in OpenGL for my CS 330: Computational Graphics and Visualization course, replicating my personal desk setup—complete with a wood-textured desk, closed laptop, wireless mouse, and an Owala water bottle. Constructed from geometric primitives like boxes, cylinders, and cones, the scene uses surface texturing and a keyboard-and-mouse-controlled virtual camera to let users navigate the space. I included this project in my ePortfolio to demonstrate my foundational proficiency in 3D modeling, spatial transformations, texture mapping, and interactive camera systems. While the original version successfully met course requirements, it relied heavily on rigid, hard-coded transformations and lacked realistic lighting and high-resolution textures, making it difficult to scale and visually flat.</p>

<p>To elevate the artifact to an industry-standard level, I'm replacing hard-coded transformations with modular code, upgrading texture resolutions, implementing realistic lighting and shadows, and refining camera navigation and starting perspectives. Shifting my focus from low-level OpenGL boilerplate to higher-level visual design and user interaction has been a rewarding challenge, teaching me how to balance technical execution with creative presentation. By mastering new graphics toolsets and structuring the codebase for future adaptability, I strengthened both my computational graphics skills and my broader software engineering growth, resulting in a far more polished, immersive ePortfolio showcase.</p>

<ul>
  <li><strong>Source Code &amp; Release:</strong> <a href="https://github.com/kemchan28/kemchan28.github.io/releases/tag/Enhancement_1">View Enhancement 1 – Software Design</a></li>
</ul>

<h2>Algorithms &amp; Data Structures</h2>

<p>For my CS 499 Algorithms and Data Structures enhancement, I redesigned the core service layer of my CS 320 Java application (<code>ContactService</code>, <code>AppointmentService</code>, and <code>TaskService</code>) to eliminate inefficient <code>O(n)</code> linear scans across unindexed collections. Rather than relying on basic lists, I paired <code>O(1)</code> ID-indexed <code>HashMap</code> storage with specialized data structures tailored to each service's primary access pattern. Specifically, I built a custom <code>PrefixTrie</code> with recursive pruning for <code>O(k+m)</code> contact prefix searches, synchronized a Red-Black tree (<code>TreeMap</code>) for <code>O(log n)</code> interval conflict detection and chronological range queries in appointments, and combined a binary min-heap <code>PriorityQueue</code> with <code>ArrayDeque</code> command stacks to support <code>O(log n)</code> priority task scheduling and <code>O(1)</code> undo/redo state history.</p>

<p>Developing these enhancements required balancing asymptotic runtime gains against memory overhead and structural synchronization constraints, directly aligning with my capstone goal of applying computer science theory to build scalable computing solutions. Keeping dual indexes synchronized during mutations—such as pruning stale trie branches without breaking shared first/last names or maintaining heap and map invariants during undo/redo transitions—sharpened my ability to manage state complexity and edge cases. To empirically verify the reliability of these algorithmic upgrades, I expanded the JUnit 5 test suite to cover boundary conditions like multi-slot rescheduling and prefix collisions, achieving 97.4% model coverage and 91.1% overall project coverage while transforming a basic CRUD backend into a scalable, high-performance service layer.</p>

<ul>
  <li><strong>Source Code &amp; Release:</strong> <a href="https://github.com/kemchan28/kemchan28.github.io/releases/tag/Enhancement_2">View Enhancement 2 – Algorithms &amp; Data Structures</a></li>
</ul>

<h2>Databases</h2>

<p>For my CS 499 Databases enhancement, I upgraded the data layer of my CS 340 Grazioso Salvare Animal Rescue Dashboard—a full-stack Python, Plotly Dash, and MongoDB web application built to filter and visualize Austin Animal Center data for search-and-rescue candidate dogs. While the original version handled basic CRUD operations, it treated MongoDB as a flat repository and relied on client-side Pandas processing for filtering and aggregation. To transform this into a scalable, production-grade database architecture, I implemented three integrated enhancements: collection-level <code>$jsonSchema</code> validation paired with Python query sanitization to enforce data integrity and prevent NoSQL injection; compound ESR (Equality, Sort, Range) and <code>2dsphere</code> geospatial indexes to eliminate full collection scans; and native server-side MongoDB aggregation pipelines to replace heavy client-side Pandas analytics with lightweight, pre-aggregated JSON payloads.</p>

<p>Approaching this project with a database engineering mindset taught me how significantly performance, security, and scalability improve when computational responsibilities are pushed down into the database engine itself. Designing an optimal compound index order that supported multiple rescue-filter presets without redundancy—while auditing legacy records to comply with strict schema rules—challenged me to carefully evaluate space-time trade-offs and validate query plans using <code>.explain()</code>. Directly aligning with my capstone outcomes in algorithmic design, industry-standard computing practices, and security-first architecture, these upgrades turned a basic CRUD prototype into an efficient, secure, and responsive data-driven application.</p>

<ul>
  <li><strong>Source Code &amp; Release:</strong> <a href="https://github.com/kemchan28/kemchan28.github.io/releases/tag/Enhancement_3">View Enhancement 3 – Databases</a></li>
</ul>
