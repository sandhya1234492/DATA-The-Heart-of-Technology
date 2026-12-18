# Data: The Heart of Technology

## A quick pocket guide to 26 technology domains

Use this guide to prepare for interviews, refresh core concepts, and connect technical decisions to user and business outcomes. Each topic has ten concise questions with model answers. Adapt the answers to your own experience instead of memorizing them word for word.

Examples use **Amazon, YouTube, GitHub, Google Maps, Netflix, and wearable technologies** as familiar product contexts. They illustrate common engineering patterns; they are not claims about any company's private implementation.

## Contents

1. [Devices and hardware](#1-devices-and-hardware)
2. [Operating systems](#2-operating-systems)
3. [Application ecosystem](#3-application-ecosystem)
4. [Frontend engineering](#4-frontend-engineering)
5. [Backend engineering](#5-backend-engineering)
6. [Databases and storage](#6-databases-and-storage)
7. [Infrastructure](#7-infrastructure)
8. [Cloud computing](#8-cloud-computing)
9. [AI and machine learning](#9-ai-and-machine-learning)
10. [Quantum computing](#10-quantum-computing)
11. [DevOps and platform engineering](#11-devops-and-platform-engineering)
12. [Cybersecurity and privacy](#12-cybersecurity-and-privacy)
13. [Networking and communication](#13-networking-and-communication)
14. [Data engineering](#14-data-engineering)
15. [Analytics and business intelligence](#15-analytics-and-business-intelligence)
16. [Multimedia and digital content](#16-multimedia-and-digital-content)
17. [Software testing and quality](#17-software-testing-and-quality)
18. [Observability and monitoring](#18-observability-and-monitoring)
19. [Distributed systems](#19-distributed-systems)
20. [Software architecture](#20-software-architecture)
21. [Automation and robotics](#21-automation-and-robotics)
22. [Blockchain and Web3](#22-blockchain-and-web3)
23. [Digital business and e-commerce](#23-digital-business-and-e-commerce)
24. [Research and emerging technology](#24-research-and-emerging-technology)
25. [Healthcare](#25-healthcare)
26. [Banking and finance](#26-banking-and-finance)

## The data lifecycle at a glance

Most products turn raw events into useful experiences through a connected lifecycle:

```mermaid
flowchart LR
    A[Devices and user actions] --> B[Capture events]
    B --> C[Validate and process]
    C --> D[Store securely]
    D --> E[Analyze and learn]
    E --> F[Deliver product value]
    F --> A
    C --> G[APIs and services]
    G --> F
    H[Identity, privacy and governance] -. applies throughout .-> B
    H -. applies throughout .-> D
```

For example, a video-view event can help a streaming service understand playback quality, support recommendations, and measure engagement. A wearable may capture activity locally and sync selected measurements to a companion app. In both cases, collection should be limited to a clear purpose and protected appropriately.

### A practical interview answer framework

For design or troubleshooting questions, state the goal, assumptions, trade-offs, failure modes, and how you would measure success. Use a named product only as an example, then explain the underlying engineering principle.

---

## 1. Devices and hardware

1. **What is the role of hardware in a data-driven product?**<br>
   Hardware senses, stores, computes, or communicates data. A wearable can measure motion; a phone can process it and present a useful summary.
2. **How do CPU and GPU differ?**<br>
   CPUs handle varied, sequential work efficiently; GPUs run many similar operations in parallel, which suits graphics and some machine-learning workloads.
3. **What is an embedded system?**<br>
   It is a computer integrated into a larger device for a focused purpose, often with limits on memory, power, and response time.
4. **What is an IoT sensor?**<br>
   It converts a physical condition—such as temperature, location, or acceleration—into a digital measurement that software can interpret.
5. **How would you design for a wearable's limited battery?**<br>
   Sample only as often as needed, batch transmissions, use low-power radios, and move non-urgent processing off the device.
6. **What is edge processing?**<br>
   It processes data near where it is produced, reducing latency and network use; a wearable might detect a possible activity locally.
7. **Why do hardware interfaces matter?**<br>
   Interfaces define how components exchange data and power. Standard interfaces simplify replacement, integration, and testing.
8. **What is a hardware bottleneck?**<br>
   It is a constrained resource—such as memory bandwidth, CPU, or network capacity—that limits overall throughput or responsiveness.
9. **How do you handle unreliable device connectivity?**<br>
   Buffer safely, attach timestamps and sequence identifiers, retry with backoff, and reconcile duplicates after reconnecting.
10. **What hardware concerns arise in a navigation app?**<br>
    GPS accuracy, sensor availability, battery use, and intermittent connectivity affect location freshness and route guidance.

## 2. Operating systems

1. **What does an operating system do?**<br>
   It manages processes, memory, files, devices, and permissions while providing interfaces that applications use.
2. **What is the difference between a process and a thread?**<br>
   A process has its own address space; threads within it share process resources and can execute concurrent work.
3. **What is virtual memory?**<br>
   It gives processes an isolated address space and maps it to physical memory, with operating-system support for protection and paging.
4. **What is a system call?**<br>
   It is a controlled request from an application to the operating system, such as reading a file or opening a network connection.
5. **Why use a real-time operating system?**<br>
   It offers predictable response bounds for time-critical tasks, such as control loops in industrial or medical devices.
6. **How do mobile operating systems protect applications?**<br>
   Sandboxing, permissions, code signing, and process isolation limit access to user data and other applications.
7. **What is a file system?**<br>
   It organizes persistent data as files and directories and manages metadata, access, and storage allocation.
8. **How can an OS affect application performance?**<br>
   Scheduling, memory pressure, background limits, and I/O behavior can affect latency, battery consumption, and throughput.
9. **What is container isolation compared with a virtual machine?**<br>
   Containers isolate processes while sharing the host kernel; virtual machines run guest operating systems on virtual hardware.
10. **How would you debug an app that works on one OS but not another?**<br>
    Reproduce on supported versions, inspect logs and permissions, compare APIs and dependencies, then add a regression test.

## 3. Application ecosystem

1. **What distinguishes a web, mobile, and desktop application?**<br>
   They differ in runtime, distribution, device access, and interaction patterns; many products combine them to serve different user contexts.
2. **What is SaaS?**<br>
   Software as a Service is software delivered and operated for users over a network, commonly with subscription-based access.
3. **What is a client-server application?**<br>
   A client presents the experience and requests operations; a server applies shared rules, accesses data, and returns results.
4. **What is a progressive web app?**<br>
   It is a web application designed to offer app-like capabilities, such as installability or offline behavior where supported.
5. **How do APIs enable an application ecosystem?**<br>
   APIs let independently developed components exchange defined requests and responses, enabling integrations and multiple clients.
6. **What is a multi-tenant SaaS product?**<br>
   It serves multiple customer organizations on shared infrastructure while logically separating their data and configuration.
7. **How would you support both mobile and web clients?**<br>
   Define stable APIs, share domain rules where appropriate, and design each interface for its platform's accessibility and usage patterns.
8. **Why is backward compatibility important?**<br>
   Clients may not update at once; compatible API evolution avoids breaking older app versions or integrations.
9. **How do you measure application quality?**<br>
   Combine task success, latency, crashes, accessibility, user feedback, and business outcomes rather than relying on one metric.
10. **What can an Amazon-like e-commerce app teach about ecosystem design?**<br>
    Search, catalog, cart, payment, fulfillment, and support are distinct capabilities that must work together consistently.

## 4. Frontend engineering

1. **What is the frontend responsible for?**<br>
   It renders the interface, collects user input, communicates with services, and communicates system state clearly.
2. **What are HTML, CSS, and JavaScript used for?**<br>
   HTML structures content, CSS styles it, and JavaScript adds behavior and interaction.
3. **What is component-based UI development?**<br>
   It composes interfaces from reusable units with explicit inputs and state, improving consistency and maintainability.
4. **What is responsive design?**<br>
   It adapts layout and interaction to screen sizes, input methods, and device capabilities.
5. **What is accessibility in frontend work?**<br>
   It makes the interface usable with assistive technologies and different abilities, using semantics, keyboard support, contrast, and clear labels.
6. **How should a UI handle loading and errors?**<br>
   Show progress, preserve user input where possible, explain the issue, and provide a safe recovery action.
7. **What is client-side state?**<br>
   It is data held by the interface to render or manage interactions; persisted business facts should have an authoritative server-side source.
8. **How can you improve frontend performance?**<br>
   Measure first, then reduce unnecessary work, optimize assets, defer noncritical code, and cache appropriately.
9. **What is cross-site scripting (XSS)?**<br>
   It is script injection into a page; prevent it with context-aware output encoding, safe APIs, and careful handling of untrusted content.
10. **How would you design a YouTube-like video page accessibly?**<br>
    Provide keyboard-operable controls, captions, descriptive labels, visible focus, and clear playback and error states.

## 5. Backend engineering

1. **What does a backend service do?**<br>
   It enforces business rules, authenticates and authorizes requests, accesses data, and returns a defined response.
2. **What makes an API RESTful?**<br>
   It models resources with standard HTTP methods and status codes, and uses stateless requests with consistent representations.
3. **What is idempotency?**<br>
   Repeating an operation with the same request has the same intended effect; an idempotency key helps make payment retries safe.
4. **What is a microservice?**<br>
   It is a separately deployable service around a bounded capability, with explicit ownership and network contracts.
5. **When would you choose synchronous versus asynchronous processing?**<br>
   Use synchronous calls when the client needs an immediate result; use asynchronous messaging for decoupled or long-running work.
6. **How should a service handle dependency failures?**<br>
   Apply timeouts, bounded retries with backoff, circuit breaking where appropriate, and a clear fallback or error.
7. **What is input validation?**<br>
   It checks type, format, range, and business constraints at a trust boundary before processing data.
8. **How do authentication and authorization differ?**<br>
   Authentication establishes who a caller is; authorization decides what that caller may do.
9. **How would you implement a simple JSON endpoint in Python?**<br>
   Use a framework's routing and validation, keep business logic separate, and return explicit status codes. For example:

   ```python
   from fastapi import FastAPI, HTTPException

   app = FastAPI()

   @app.get("/videos/{video_id}")
   def get_video(video_id: str):
       video = find_video(video_id)
       if video is None:
           raise HTTPException(status_code=404, detail="Video not found")
       return {"id": video.id, "title": video.title}
   ```

10. **How do you make a backend observable?**<br>
    Emit structured logs, service metrics, and distributed traces with request correlation, while avoiding sensitive payloads.

## 6. Databases and storage

1. **When would you choose a relational database?**<br>
   Choose it for structured relationships, transactions, constraints, and query needs that benefit from SQL.
2. **When might a document database fit?**<br>
   It can fit flexible, aggregate-shaped records when access patterns and consistency requirements align with its model.
3. **What is a database index?**<br>
   It is an auxiliary structure that can speed up reads at the cost of storage and write overhead.
4. **What does ACID mean?**<br>
   Atomicity, consistency, isolation, and durability describe properties that make database transactions dependable.
5. **What is a cache, and what is cache invalidation?**<br>
   A cache stores reusable results for faster access; invalidation ensures stale values are refreshed or removed.
6. **What is the difference between a data lake and a data warehouse?**<br>
   A lake can hold varied raw data; a warehouse stores curated, structured data optimized for analytics.
7. **What is database normalization?**<br>
   It structures relational data to reduce duplication and update anomalies, balanced against query complexity.
8. **How would you model video metadata?**<br>
   Separate stable video attributes from high-volume events such as views; define keys and indexes around actual query patterns.
9. **How do you protect stored data?**<br>
   Apply least-privilege access, encryption, backups, retention rules, audit logging, and tested recovery procedures.
10. **How can SQL aggregate daily orders?**<br>
    Use a date grouping and aggregate function, after checking the relevant time zone and order-status definition:

    ```sql
    SELECT DATE(created_at) AS order_day, COUNT(*) AS order_count
    FROM orders
    WHERE status = 'completed'
    GROUP BY DATE(created_at)
    ORDER BY order_day;
    ```

## 7. Infrastructure

1. **What is infrastructure in software delivery?**<br>
   It is the compute, network, storage, and supporting systems needed to build, deploy, and operate software.
2. **How do CPU, memory, and storage constraints differ?**<br>
   CPU limits computation, memory limits active working data, and storage limits durable capacity and I/O.
3. **What is virtualization?**<br>
   It abstracts physical resources into virtual machines or devices, enabling isolation and flexible allocation.
4. **What is a container?**<br>
   It packages an application and its dependencies in an isolated process environment that shares the host kernel.
5. **What is a data center?**<br>
   It is a facility containing computing, storage, networking, power, and cooling systems.
6. **How does a load balancer help?**<br>
   It distributes requests across healthy targets and can improve capacity and availability.
7. **What is high availability?**<br>
   It is the ability to keep a service usable despite component failures, supported by redundancy and recovery design.
8. **How would you plan infrastructure capacity?**<br>
   Measure workload patterns, forecast growth, load-test, set headroom, and define scaling and overload behavior.
9. **Why is infrastructure as code useful?**<br>
   It makes infrastructure changes reviewable, repeatable, and easier to reproduce across environments.
10. **What infrastructure might a Maps-like service need?**<br>
    It needs dependable network paths, compute for route requests, storage for map data, and capacity for variable geographic demand.

## 8. Cloud computing

1. **What is cloud computing?**<br>
   It provides on-demand computing resources over a network, often with elastic capacity and managed services.
2. **How do IaaS, PaaS, and SaaS differ?**<br>
   IaaS provides virtualized resources, PaaS provides a managed application platform, and SaaS provides a complete application.
3. **What is serverless computing?**<br>
   It lets teams run code or services without managing underlying servers directly; scaling and billing are often tied to usage.
4. **What is a cloud region and availability zone?**<br>
   A region is a geographic area; zones are separated failure domains within a region.
5. **What is the shared-responsibility model?**<br>
   The provider secures the cloud infrastructure, while the customer remains responsible for areas such as identities, data, and configuration.
6. **When is a managed database useful?**<br>
   It can reduce operational work for patching, backups, and availability, while the team still owns schema and access decisions.
7. **What is hybrid cloud?**<br>
   It combines private or on-premises environments with public cloud services, requiring deliberate connectivity and governance.
8. **How can cloud costs be controlled?**<br>
   Tag resources, set budgets, right-size capacity, remove idle resources, and review data transfer and storage lifecycle costs.
9. **How do you choose a cloud storage class?**<br>
   Match access frequency, retrieval latency, durability, and retention needs to the cost model.
10. **How might a Netflix-like streaming product use cloud concepts?**<br>
    Discuss elastic compute, content delivery, regional resilience, and observability as general design patterns, not assertions about proprietary internals.

## 9. AI and machine learning

1. **How do AI, machine learning, and deep learning relate?**<br>
   AI is the broad field; machine learning learns patterns from data, and deep learning uses multi-layer neural networks.
2. **What is supervised learning?**<br>
   It learns a mapping from labeled examples, such as predicting a category from historical inputs.
3. **What is overfitting?**<br>
   A model memorizes training-specific patterns and performs poorly on unseen data; validation, regularization, and representative data help.
4. **What is a recommendation system?**<br>
   It ranks relevant items for a user or context using signals such as item attributes, behavior, and constraints.
5. **How might a video platform evaluate recommendations?**<br>
   Use offline ranking metrics and controlled online experiments, while also monitoring diversity, user satisfaction, and unintended effects.
6. **What is generative AI?**<br>
   It generates new content—such as text, images, or code—based on learned patterns and user-provided context.
7. **What is retrieval-augmented generation (RAG)?**<br>
   It retrieves relevant, permission-checked information and supplies it to a language model to ground an answer in a knowledge source.
8. **What is data leakage in model evaluation?**<br>
   It occurs when training uses information unavailable at prediction time, making evaluation results misleading.
9. **How do you monitor a model in production?**<br>
   Track quality, latency, cost, data and concept drift, safety, and performance across relevant user groups.
10. **What are responsible-AI considerations?**<br>
    Assess privacy, bias, explainability, safety, human oversight, and whether the model is appropriate for the decision's impact.

## 10. Quantum computing

1. **What is a qubit?**<br>
   A qubit is a quantum information unit that can be represented as a combination of basis states until measurement.
2. **What is superposition?**<br>
   It is a quantum state represented as a combination of possible basis states; measurement yields a classical outcome probabilistically.
3. **What is entanglement?**<br>
   It is a joint quantum relationship whose correlations cannot be described as independent states.
4. **How does a quantum computer differ from a classical computer?**<br>
   It uses quantum states and operations; it is not automatically faster and benefits only certain problem structures.
5. **What is a quantum gate?**<br>
   It is an operation that transforms one or more qubits as part of a quantum circuit.
6. **Why are quantum measurements probabilistic?**<br>
   Measurement samples outcomes according to the quantum state's probability distribution, so algorithms may require repeated runs.
7. **What is quantum error correction?**<br>
   It encodes logical information across physical qubits to detect and correct errors without directly copying unknown quantum states.
8. **What is quantum simulation?**<br>
   It uses a quantum system or computer to model quantum behavior that may be difficult to simulate classically.
9. **Is quantum machine learning ready to replace conventional ML?**<br>
   No. It remains an active research area; practical advantage, scale, and suitable data-loading methods must be demonstrated.
10. **How should an engineer assess a quantum use case?**<br>
    Define the problem, compare classical baselines, estimate hardware and error requirements, and verify any claimed advantage experimentally.

## 11. DevOps and platform engineering

1. **What is DevOps?**<br>
   It is a set of practices that joins development and operations through collaboration, automation, and fast feedback.
2. **What is CI/CD?**<br>
   Continuous integration frequently validates changes; continuous delivery or deployment automates preparing or releasing them.
3. **What is a deployment pipeline?**<br>
   It is a controlled sequence of build, test, security, and release steps that moves changes toward production.
4. **What is infrastructure as code?**<br>
   It defines infrastructure declaratively or programmatically so changes can be reviewed and reproduced.
5. **What is a container image?**<br>
   It is an immutable package of an application and its runtime dependencies used to create containers.
6. **What problem does Kubernetes solve?**<br>
   It orchestrates containerized workloads, including scheduling, service discovery, and desired-state management, with operational complexity of its own.
7. **What is a rollback strategy?**<br>
   It restores a known-good version or configuration when a release causes unacceptable impact.
8. **What is platform engineering?**<br>
   It builds supported internal tools and workflows that help product teams deliver software safely and efficiently.
9. **How does GitHub support collaborative delivery?**<br>
   Version control, pull requests, code review, and automated checks create an auditable workflow for proposing and validating changes.
10. **What makes a good CI pipeline?**<br>
    It is fast, reliable, secure, gives actionable feedback, and tests the risks relevant to each change.

## 12. Cybersecurity and privacy

1. **What is the principle of least privilege?**<br>
   Give each user, service, and process only the permissions needed for its task, and remove access when it is no longer needed.
2. **How do authentication and authorization differ?**<br>
   Authentication verifies identity; authorization evaluates permissions for a requested action or resource.
3. **What is encryption at rest and in transit?**<br>
   At-rest encryption protects stored data; in-transit encryption protects data exchanged over a communication channel.
4. **What is multifactor authentication?**<br>
   It requires evidence from multiple factor categories, reducing reliance on a single compromised credential.
5. **What is a threat model?**<br>
   It identifies assets, trust boundaries, adversaries, attack paths, and mitigations before or during design.
6. **How should an application store passwords?**<br>
   Store salted, slow password hashes using a modern password-hashing algorithm; never store recoverable plaintext passwords.
7. **What is a security incident response plan?**<br>
   It defines how to detect, contain, investigate, recover from, and learn from security incidents.
8. **How do privacy and security differ?**<br>
   Security protects systems and data from unauthorized access; privacy governs appropriate collection, use, sharing, and retention.
9. **How can a location app reduce privacy risk?**<br>
   Request location only when needed, explain the purpose, minimize precision and retention, and provide meaningful controls.
10. **What is defense in depth?**<br>
    It layers preventive, detective, and recovery controls so one failed safeguard does not expose the whole system.

## 13. Networking and communication

1. **What is DNS?**<br>
   The Domain Name System translates names into records such as IP addresses that clients use to reach services.
2. **What is the difference between TCP and UDP?**<br>
   TCP provides ordered, reliable byte-stream delivery; UDP has lower protocol overhead but does not guarantee delivery or ordering.
3. **What is HTTP?**<br>
   It is an application protocol for requests and responses, commonly used by browsers and APIs.
4. **What does HTTPS add?**<br>
   It uses TLS to authenticate the server and protect confidentiality and integrity in transit.
5. **What is latency versus bandwidth?**<br>
   Latency is delay; bandwidth is the rate of data transfer. Both affect user experience differently.
6. **What is a content delivery network (CDN)?**<br>
   It serves cached content from locations closer to users, reducing delivery time and origin load.
7. **What is a WebSocket?**<br>
   It provides a persistent, bidirectional connection useful for interactive updates, when its lifecycle and scaling are managed.
8. **What is a network timeout?**<br>
   It is a bound on how long a client waits for an operation, preventing indefinite resource use.
9. **How can a Maps-like app work with weak connectivity?**<br>
   Cache appropriate map data, show its freshness, queue safe actions, and clearly distinguish unavailable live information.
10. **What is Bluetooth commonly used for?**<br>
    It enables short-range communication, often between a phone and accessories such as a wearable, with platform permissions and pairing.

## 14. Data engineering

1. **What is ETL?**<br>
   Extract, transform, load moves data from sources, transforms it, and then loads the result into a target.
2. **What is ELT?**<br>
   Extract, load, transform loads source data first and transforms it within the destination platform.
3. **What is a data pipeline?**<br>
   It is a repeatable workflow that moves and transforms data, with validation, monitoring, and recovery.
4. **What is batch processing?**<br>
   It processes collected records on a schedule or in bounded groups, often for reporting or large-scale transformations.
5. **What is stream processing?**<br>
   It processes events continuously or in small windows to support low-latency use cases.
6. **What does Kafka provide?**<br>
   Kafka is a distributed event-streaming platform that stores ordered records within partitions and lets consumers process them independently.
7. **How do you handle duplicate events?**<br>
   Use stable event identifiers and idempotent writes or deduplication rules, while defining how long duplicates can arrive.
8. **What is data quality?**<br>
   It is fitness for use, measured through properties such as completeness, validity, consistency, timeliness, and accuracy.
9. **How might a wearable data pipeline work?**<br>
   Validate measurements on sync, preserve timestamps and provenance, apply consent and retention rules, then aggregate for user insights.
10. **What is a data contract?**<br>
    It documents a producer's schema, semantics, quality expectations, and compatibility rules for consumers.

## 15. Analytics and business intelligence

1. **What is business intelligence?**<br>
   BI turns governed data into reports and analysis that help people understand performance and make decisions.
2. **What is a KPI?**<br>
   A key performance indicator is a measurable signal tied to an objective, with a defined calculation and owner.
3. **What is a dashboard?**<br>
   It presents a focused set of metrics and context so users can monitor a process or answer recurring questions.
4. **What is a leading versus lagging indicator?**<br>
   Leading indicators may signal future outcomes; lagging indicators measure results that have already occurred.
5. **Why define metric semantics?**<br>
   Shared definitions prevent teams from comparing numbers that differ in population, time window, or business meaning.
6. **What is cohort analysis?**<br>
   It compares groups that share a starting attribute or time period, such as users who joined in a given month.
7. **What is an A/B test?**<br>
   It randomly assigns eligible users to variants to estimate a change's effect, subject to sound design and ethical review.
8. **How would you analyze an e-commerce funnel?**<br>
   Measure qualified users at each step, identify drop-offs, segment carefully, and validate instrumentation before recommending a change.
9. **How do you avoid misleading charts?**<br>
   Use suitable scales, show units and time ranges, disclose filters, and include enough context to interpret the result.
10. **How can wearable data become a useful insight?**<br>
    Aggregate relevant measurements into understandable trends, communicate uncertainty, and avoid presenting a general signal as a diagnosis.

## 16. Multimedia and digital content

1. **What is a codec?**<br>
   A codec encodes and decodes media, trading off file size, quality, computation, and compatibility.
2. **What is adaptive bitrate streaming?**<br>
   It switches among encoded quality levels as network conditions change to reduce interruptions and use available bandwidth.
3. **Why transcode video?**<br>
   Transcoding creates formats, resolutions, or bitrates suited to different devices, networks, and playback needs.
4. **What is a media manifest?**<br>
   It describes available segments and representations so a compatible player can request the stream.
5. **What are captions and subtitles for?**<br>
   They support accessibility, comprehension, and language access; captions can include meaningful non-speech audio information.
6. **How should images be optimized for a web page?**<br>
   Choose suitable dimensions and formats, compress appropriately, and provide responsive variants and descriptive alternative text.
7. **What is a content delivery network's role in streaming?**<br>
   It caches and delivers media closer to viewers, which can reduce origin load and improve delivery performance.
8. **How do you protect uploaded media?**<br>
   Validate file type and size, scan or process in isolation, enforce access controls, and avoid trusting client-provided metadata.
9. **What is a digital rights management system?**<br>
   DRM controls access to protected media through licensing and compatible playback mechanisms; it does not replace broader security.
10. **How can a YouTube-like product handle a media upload?**<br>
    Accept and validate the upload, store it safely, process renditions asynchronously, then publish playback metadata when ready.

## 17. Software testing and quality

1. **What is unit testing?**<br>
   It tests a small unit in isolation, making defects quick to locate and feedback fast.
2. **What is integration testing?**<br>
   It checks that components work together across a boundary, such as an API and its database.
3. **What is end-to-end testing?**<br>
   It exercises a user journey through the integrated system, catching issues that isolated tests may miss.
4. **What is regression testing?**<br>
   It reruns checks to ensure a change has not broken previously working behavior.
5. **What is a test pyramid?**<br>
   It is a heuristic favoring many fast, focused tests and fewer slower, broad tests; the right mix depends on risk.
6. **How do you test an API?**<br>
   Cover valid and invalid inputs, authorization, status codes, boundary conditions, and dependency failures.
7. **What is performance testing?**<br>
   It evaluates latency, throughput, and resource use under expected and stressed workloads.
8. **How do you test a recommendation feature?**<br>
   Test ranking logic and data contracts offline, then evaluate user impact with guarded experiments and safety metrics.
9. **What is a flaky test?**<br>
   It passes or fails inconsistently without relevant code changes; identify nondeterminism instead of repeatedly ignoring failures.
10. **What does software quality include beyond correctness?**<br>
    Reliability, security, accessibility, maintainability, performance, and fitness for user needs.

## 18. Observability and monitoring

1. **What is observability?**<br>
   It is the ability to infer a system's internal state from emitted signals, especially for questions not anticipated in advance.
2. **How do logs, metrics, and traces differ?**<br>
   Logs record events, metrics summarize measurements over time, and traces follow a request across components.
3. **What is a service-level indicator (SLI)?**<br>
   An SLI is a quantitative measure of service behavior, such as successful-request ratio or latency.
4. **What is an SLO?**<br>
   A service-level objective is a target for an SLI over a defined period.
5. **What makes an alert useful?**<br>
   It signals actionable user or service impact, has a clear owner, and links to diagnosis or mitigation guidance.
6. **What is a high-cardinality metric?**<br>
   It has many unique label combinations, which can increase storage and query cost; avoid labels like raw user IDs.
7. **Why use distributed tracing?**<br>
   It helps locate latency and errors across service boundaries by connecting spans under a trace context.
8. **What should a dashboard show during an incident?**<br>
   User-facing health, traffic, errors, latency, saturation, recent changes, and dependency status.
9. **How can a team monitor a streaming service?**<br>
   Track playback-start success, rebuffering, latency, errors, and regional patterns, with privacy-conscious aggregation.
10. **What is an incident postmortem?**<br>
    It is a blameless review of impact, contributing conditions, response, and concrete changes to reduce recurrence.

## 19. Distributed systems

1. **What is a distributed system?**<br>
   It is a set of independent computers that communicate over a network to provide a coordinated capability.
2. **Why are distributed systems difficult?**<br>
   Networks fail or delay, components have partial knowledge, clocks differ, and retries can duplicate work.
3. **What is eventual consistency?**<br>
   Replicas may temporarily differ but converge if updates stop and propagation succeeds; it is unsuitable for every operation.
4. **What is the CAP theorem?**<br>
   During a network partition, a distributed data system must trade off immediate consistency against availability for affected operations.
5. **What is a message queue useful for?**<br>
   It buffers work and decouples producers from consumers, improving resilience when processing rates differ.
6. **What is event-driven architecture?**<br>
   Components communicate through events that record facts, enabling asynchronous reactions but requiring schema and delivery discipline.
7. **How do you handle retries safely?**<br>
   Use timeouts, bounded exponential backoff with jitter, idempotent processing, and a dead-letter or escalation path.
8. **What is a distributed transaction?**<br>
   It coordinates changes across multiple resources; alternatives such as sagas use local transactions and compensating actions.
9. **How might an e-commerce order flow use distributed services?**<br>
   Order, inventory, payment, and shipping steps can coordinate asynchronously, with explicit states and recovery for partial failure.
10. **What is a partition key?**<br>
    It determines how records are distributed; choose one that balances load while supporting important access patterns.

## 20. Software architecture

1. **What is software architecture?**<br>
   It is the structure and key decisions that shape a system's components, interactions, quality attributes, and evolution.
2. **What is a design pattern?**<br>
   It is a reusable approach to a recurring design problem, not a rule to apply without context.
3. **What is domain-driven design?**<br>
   It aligns software models and team language with a business domain, using boundaries to manage complexity.
4. **What is a monolith?**<br>
   It is an application deployed as a unit; a well-structured monolith can be simpler to build and operate than premature services.
5. **How do you choose service boundaries?**<br>
   Group cohesive business capabilities, data ownership, and change patterns; minimize chatty cross-service workflows.
6. **What is an API gateway?**<br>
   It is an entry point that can route requests and apply shared concerns such as authentication or rate limits.
7. **What are non-functional requirements?**<br>
   They describe qualities such as reliability, latency, security, scalability, and maintainability.
8. **How would you sketch a video delivery architecture?**<br>
   Separate upload, media processing, metadata, playback delivery, and analytics; use queues for long-running work and a CDN for media.
9. **How do architecture decisions get documented?**<br>
   Record context, options, decision, consequences, and revisit triggers in a concise architecture decision record.
10. **What trade-offs matter in a Maps-like design?**<br>
    Balance route freshness, response latency, geographic coverage, offline capability, cost, and location privacy.

## 21. Automation and robotics

1. **What is automation?**<br>
   It uses software or machines to perform repeatable tasks with reduced manual intervention.
2. **What is robotic process automation (RPA)?**<br>
   RPA automates rule-based interactions with digital systems, often through user-interface workflows.
3. **How does industrial automation differ from RPA?**<br>
   Industrial automation controls physical processes and equipment; RPA automates digital business tasks.
4. **What is a robot control loop?**<br>
   It senses the environment, computes a response, and acts, often repeatedly under timing constraints.
5. **What is a digital twin?**<br>
   It is a digital representation connected to a physical asset or process, used for monitoring or simulation.
6. **How should automation failures be handled?**<br>
   Detect them, stop safely when needed, preserve state, alert an operator, and provide a controlled recovery path.
7. **What is robotic perception?**<br>
   It interprets sensor input—such as camera or depth data—to estimate objects, position, or surroundings.
8. **Why is human oversight important?**<br>
   It enables intervention when automation is uncertain, high-impact, or operating outside validated conditions.
9. **How can warehouse robotics be evaluated?**<br>
   Measure task success, throughput, safety incidents, recovery time, and effects on workers and surrounding systems.
10. **What makes autonomous systems safety-critical?**<br>
    Their actions can affect physical safety, so validation, fail-safe design, monitoring, and operating limits are essential.

## 22. Blockchain and Web3

1. **What is a blockchain?**<br>
   It is a replicated ledger whose records are linked and validated under a protocol shared by network participants.
2. **What is a consensus mechanism?**<br>
   It is the protocol by which participants agree on ledger state and transaction ordering.
3. **What is a smart contract?**<br>
   It is code executed by a blockchain platform, often controlling state transitions under predefined rules.
4. **What is a decentralized application?**<br>
   It combines a user interface with smart contracts or decentralized services, while often still relying on conventional infrastructure.
5. **What is a public and private key used for?**<br>
   A private key authorizes cryptographic operations; a corresponding public key can be used to verify signatures.
6. **What is a blockchain oracle?**<br>
   It supplies external information to a contract; it introduces trust and integrity risks that must be designed for.
7. **What is a common blockchain trade-off?**<br>
   Decentralization, throughput, latency, cost, and governance can conflict; the right balance depends on the use case.
8. **Why are smart-contract audits important?**<br>
   Contract bugs can be difficult to reverse after deployment, so review, testing, and constrained design are critical.
9. **When is a blockchain unnecessary?**<br>
   If a trusted organization can operate a conventional database and shared write access is not needed, a ledger may add needless cost.
10. **How should digital assets be secured?**<br>
    Protect keys with strong custody controls, access separation, recovery processes, and careful transaction approval.

## 23. Digital business and e-commerce

1. **What is an e-commerce platform?**<br>
   It connects product discovery, catalog, pricing, checkout, payment, fulfillment, and customer service.
2. **What is a conversion funnel?**<br>
   It represents steps toward an outcome, such as viewing a product, adding it to a cart, and completing a purchase.
3. **How should inventory be represented?**<br>
   Model availability with clear states and update rules; account for concurrent orders and delayed synchronization.
4. **What is a payment authorization?**<br>
   It confirms that a payment method may fund a transaction under specified conditions; capture and settlement are separate concepts.
5. **What is order fulfillment?**<br>
   It is the process of picking, packing, shipping, and tracking an order after purchase.
6. **Why are idempotent checkout operations important?**<br>
   Network retries must not create duplicate orders or charges; stable operation identifiers help enforce this.
7. **How can product recommendations help a store?**<br>
   They can improve discovery when relevant, but should be evaluated for user value, fairness, and unwanted effects.
8. **What is customer relationship management (CRM)?**<br>
   CRM systems organize customer interactions and related business processes, subject to access and privacy controls.
9. **What is enterprise resource planning (ERP)?**<br>
   ERP integrates core business processes such as finance, procurement, inventory, and operations.
10. **What can an Amazon-like marketplace illustrate in an interview?**<br>
    Discuss catalog scale, search relevance, checkout reliability, seller integration, delivery tracking, and measurable customer experience.

## 24. Research and emerging technology

1. **What is edge computing?**<br>
   It places compute near data sources or users to reduce latency, bandwidth use, or dependence on a central cloud.
2. **What is spatial computing?**<br>
   It blends digital content with spatial context and interaction, often using sensors and augmented or virtual reality.
3. **What is bioinformatics?**<br>
   It applies computation and data analysis to biological information, requiring domain-aware validation and privacy safeguards.
4. **What is a digital twin used for?**<br>
   It can monitor, simulate, or optimize a physical system using a model connected to operational data.
5. **How should an emerging technology be evaluated?**<br>
   Start with a user or business problem, compare mature alternatives, test assumptions, and measure cost, risk, and benefit.
6. **What is a proof of concept?**<br>
   It is a limited experiment designed to test a specific technical or product assumption before broader investment.
7. **What is the difference between a prototype and production system?**<br>
   A prototype explores feasibility; production needs security, reliability, accessibility, maintainability, and operational ownership.
8. **How can edge AI support a wearable?**<br>
   A small local model may provide timely detection while limiting transmission, but accuracy, battery, and update constraints matter.
9. **What is technology readiness?**<br>
   It describes how mature a technology is for a particular environment; maturity should be judged against the intended deployment.
10. **How can teams avoid hype-driven decisions?**<br>
    Set measurable success criteria, include a baseline, disclose uncertainty, and stop if evidence does not justify continued investment.

## 25. Healthcare

1. **What makes healthcare data sensitive?**<br>
   It can reveal highly personal information and may affect a person's dignity, safety, or access to services.
2. **What is interoperability in healthcare?**<br>
   It is the ability of health systems to exchange and use data with consistent meaning and appropriate authorization.
3. **Why is data provenance important for patient records?**<br>
   It shows where information came from, when it was recorded, and how it was changed, supporting interpretation and audit.
4. **How should medical images be handled?**<br>
   Preserve image quality and metadata, control access, maintain audit trails, and support reliable clinical workflows.
5. **What is a clinical decision-support system?**<br>
   It provides information or recommendations to assist clinicians; it should communicate limitations and preserve clinical oversight.
6. **How can wearable health data be used responsibly?**<br>
   Explain what is measured, validate intended uses, protect consent and privacy, and avoid presenting wellness signals as diagnosis.
7. **What is role-based access control (RBAC)?**<br>
   It assigns permissions to roles so access can reflect job responsibilities, with audit and least-privilege review.
8. **Why are audit logs important in healthcare systems?**<br>
   They record access and changes to sensitive records, supporting accountability and investigation.
9. **How should a healthcare data integration be tested?**<br>
   Test schema and terminology mappings, consent and access rules, error handling, provenance, and safe behavior with incomplete data.
10. **How do availability and privacy interact in healthcare?**<br>
    Systems must support timely care while limiting access to authorized purposes; design both continuity and privacy controls.

## 26. Banking and finance

1. **What is a financial transaction?**<br>
   It is a recorded movement or obligation of value, with defined participants, amount, time, and status.
2. **What is a ledger?**<br>
   It is an authoritative record of financial entries, designed to preserve traceability and support reconciliation.
3. **What is transaction atomicity?**<br>
   It ensures a transaction's changes succeed together or do not take effect, preventing partial updates.
4. **What is reconciliation?**<br>
   It compares independent records to identify and resolve mismatches in amounts, status, or timing.
5. **What is credit scoring?**<br>
   It estimates credit risk from permitted information under a defined model; fairness, explainability, and regulation matter.
6. **What is fraud detection?**<br>
   It identifies suspicious activity using rules, analytics, or models, while balancing false positives and missed fraud.
7. **Why are idempotency and auditability essential in payments?**<br>
   Idempotency helps avoid duplicate effects on retries; audit trails support investigation and financial control.
8. **What is a chargeback?**<br>
   It is a payment reversal process initiated through a payment provider or issuer, with evidence and deadlines to manage.
9. **How should sensitive financial data be protected?**<br>
   Minimize collection, restrict access, encrypt data, monitor use, and follow applicable legal and regulatory requirements.
10. **How would you design a reliable funds-transfer workflow?**<br>
    Validate authorization and limits, record an auditable transaction, use atomic or recoverable state transitions, and reconcile outcomes.

---

## Cross-domain architecture: an illustrative video experience

This simplified diagram shows how devices, application services, data systems, and delivery infrastructure can work together. Real systems differ by product, scale, and requirements.

```mermaid
flowchart TB
    U[Viewer] --> C[Web or mobile client]
    C --> API[API layer]
    API --> AUTH[Identity and access]
    API --> META[Catalog and metadata]
    C --> CDN[Content delivery network]
    CDN --> MEDIA[Encoded media storage]
    UP[Creator upload] --> INGEST[Ingestion and validation]
    INGEST --> QUEUE[Processing queue]
    QUEUE --> TRANSCODE[Transcoding workers]
    TRANSCODE --> MEDIA
    C --> EVENTS[Playback and interaction events]
    EVENTS --> PIPE[Stream or batch pipeline]
    PIPE --> STORE[Analytics storage]
    STORE --> REC[Recommendation and reporting]
    REC --> META
    OBS[Logs, metrics and traces] -. monitors .-> API
    OBS -. monitors .-> TRANSCODE
```

## Quick glossary

| Term | Short definition |
|---|---|
| API | A defined interface through which software components communicate. |
| Availability | The degree to which a service is usable when needed. |
| Data governance | Policies and accountability for data quality, access, use, and lifecycle. |
| Latency | The time taken for an operation or response. |
| Scalability | The ability to handle growth in workload or users. |
| Throughput | The amount of work completed per unit of time. |
| Trade-off | A deliberate choice where improving one quality may affect another. |

## Final interview reminder

Strong answers connect **technology → data → user outcome**. Explain why a design fits the requirements, how it fails, how you protect users, and which measurements would show whether it works.
