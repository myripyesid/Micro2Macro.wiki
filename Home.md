Micro2Macro Wiki
This is the Micro2Macro wiki. Here you will find the details behind every stage of the product development cycle, including sprints, technical decisions, architecture, systems, programming languages, frameworks, and the history of how the product was developed.
The project will be built using the SCRUM methodology.
The MVP will be completed by Sprint 4, starting from Sprint 0.
---
1. Project Overview
1.1 Project Vision
> [Describe the long-term vision of Micro2Macro.]
1.2 Problem Statement
> [Describe the problem Micro2Macro is intended to solve.]
1.3 Target Market
> [Describe the type of businesses Micro2Macro is designed for.]
1.4 Target Users
[User type]
[User type]
[User type]
1.5 Value Proposition
> [Explain why a business would use Micro2Macro instead of its current solution.]
1.6 Business Model
> [Describe the SaaS business model.]
1.7 Project Objectives
Business Objectives
[Objective]
[Objective]
[Objective]
Technical Objectives
[Objective]
[Objective]
[Objective]
Learning Objectives
[Skill / technology]
[Skill / technology]
[Skill / technology]
---
2. Product Requirements
2.1 Functional Requirements
[Requirement]
[Requirement]
[Requirement]
2.2 Non-Functional Requirements
Performance
Scalability
Security
Availability
Maintainability
Reliability
Observability
> [Define measurable requirements where possible.]
2.3 User Roles
Role	Description	Permissions
[Role]	[Description]	[Permissions]
[Role]	[Description]	[Permissions]
[Role]	[Description]	[Permissions]
2.4 User Stories
[User story]
[User story]
[User story]
2.5 Product Backlog
> [Link to the product backlog.]
---
3. Domain Model
3.1 Domain Overview
> [Explain how the target business operates and how Micro2Macro represents that operation.]
3.2 Core Entities
Company
User
Customer
Advisor
Product
Product Variant
Order
Order Item
Inventory
Production
Shipment
Notification
> [Modify this list as the domain evolves.]
3.3 Domain Rules
> [Document important business rules.]
Examples:
[Business rule]
[Business rule]
[Business rule]
3.4 Order Lifecycle
> [Describe the possible order states and the rules governing transitions between them.]
3.5 Inventory Rules
> [Describe how inventory is created, reserved, consumed, released, and updated.]
3.6 Production Rules
> [Describe how production is triggered and managed.]
---
4. System Architecture
4.1 Architecture Overview
> [Describe the overall architecture.]
4.2 Architectural Style
> [Document the selected architectural style.]
Current decision: [e.g. Modular Monolith]
4.3 System Components
Frontend
Backend API
Database
Cache
Background Workers
Authentication
External Integrations
AI Services
Infrastructure
4.4 Backend Modules
Module	Responsibility
Authentication	[Description]
Companies	[Description]
Customers	[Description]
Products	[Description]
Orders	[Description]
Inventory	[Description]
Production	[Description]
Notifications	[Description]
AI	[Description]
4.5 Important System Flows
> [Document important interactions between components.]
Examples:
Catalog → API → Order
Order → Inventory
Order → Advisor
Order → Production
WhatsApp → AI → Order Proposal
4.6 Scalability Strategy
> [Describe how the architecture can evolve as the number of users and companies increases.]
4.7 Failure Handling
> [Describe how failures are detected, handled, retried, and recovered.]
---
5. Technology Stack
5.1 Programming Languages
Technology	Purpose	Version
Python	Backend	[Version]
TypeScript	Frontend	[Version]
[Language]	[Purpose]	[Version]
5.2 Frameworks
Framework	Purpose	Version
FastAPI	Backend API	[Version]
[Framework]	[Purpose]	[Version]
5.3 Databases and Storage
Technology	Purpose	Version
PostgreSQL	Primary database	[Version]
Redis	Cache / queue	[Version]
[Technology]	[Purpose]	[Version]
5.4 Infrastructure
Linux
Docker
Nginx
[CI/CD system]
[Monitoring system]
[Backup system]
5.5 External Services
Service	Purpose
[Service]	[Purpose]
[Service]	[Purpose]
[Service]	[Purpose]
---
6. Architecture Decision Records
This section documents significant technical decisions and the reasoning behind them.
ADR-001 — [Decision Title]
Status: [Proposed / Accepted / Rejected / Superseded]
Context
> [What problem or requirement led to this decision?]
Decision
> [What was decided?]
Alternatives Considered
[Alternative]
[Alternative]
[Alternative]
Reasoning
> [Why was this option selected?]
Consequences
Advantages
[Advantage]
[Advantage]
Disadvantages
[Disadvantage]
[Disadvantage]
---
ADR-002 — [Decision Title]
Status: [Status]
Context
> [Context]
Decision
> [Decision]
Alternatives Considered
[Alternative]
[Alternative]
Reasoning
> [Reasoning]
Consequences
> [Consequences]
---
7. Database
7.1 Data Model
> [Describe the database architecture.]
7.2 Schema
> [Link to schema documentation.]
7.3 Entity Relationships
> [Document important relationships.]
7.4 Multi-Tenancy
> [Describe how tenant/company isolation is implemented.]
7.5 Indexing Strategy
> [Document important indexes and why they exist.]
7.6 Transactions
> [Document operations that require transactional guarantees.]
7.7 Concurrency
> [Document concurrency problems and their solutions.]
7.8 Database Performance
> [Document query optimization, benchmarks, and bottlenecks.]
7.9 Migrations
> [Describe the database migration strategy.]
---
8. API
8.1 API Design
> [Describe API design principles and conventions.]
8.2 Authentication
> [Describe the authentication mechanism.]
8.3 Authorization
> [Describe roles, permissions, and access control.]
8.4 Tenant Isolation
> [Describe how API requests are associated with a tenant.]
8.5 Endpoints
> [Link to API documentation.]
8.6 Error Handling
> [Describe the API error format and handling strategy.]
8.7 API Versioning
> [Describe the API versioning strategy.]
8.8 Rate Limiting
> [Describe rate limiting strategy.]
---
9. Multi-Tenancy
9.1 Tenant Model
> [Describe how companies are represented within the system.]
9.2 Data Isolation
> [Explain how one company's data is protected from other companies.]
9.3 Tenant Resolution
> [Explain how the system determines the tenant associated with a request.]
9.4 Tenant Configuration
> [Document configuration that can differ between companies.]
9.5 Tenant Scaling
> [Describe how the architecture will handle increasing numbers of tenants.]
---
10. Asynchronous Processing
10.1 Background Tasks
> [List operations that should execute asynchronously.]
10.2 Queue System
> [Describe the queue technology and why it was selected.]
10.3 Workers
> [Describe worker responsibilities.]
10.4 Retry Strategy
> [Describe how failed jobs are retried.]
10.5 Idempotency
> [Document operations that must be safe to execute multiple times.]
---
11. Real-Time Communication
11.1 Requirements
> [Explain why real-time communication is required.]
11.2 Technology
> [WebSockets / SSE / Other]
11.3 Events
Event	Trigger	Consumers
[Event]	[Trigger]	[Consumers]
[Event]	[Trigger]	[Consumers]
11.4 Connection Management
> [Describe connection lifecycle and failure handling.]
---
12. AI & LLM Integration
12.1 Objectives
> [Describe why AI is being integrated into Micro2Macro.]
12.2 AI Use Cases
WhatsApp order extraction
Customer support
Sales follow-up
Business assistant
[Other]
12.3 AI Architecture
> [Describe how LLMs interact with the application.]
12.4 Models
Model	Provider	Purpose	Cost
[Model]	[Provider]	[Purpose]	[Cost]
12.5 Structured Outputs
> [Describe how model outputs are structured and validated.]
12.6 Tool Calling
> [Document the tools/functions available to AI agents.]
Tool	Purpose	Allowed Actions
[Tool]	[Purpose]	[Actions]
[Tool]	[Purpose]	[Actions]
12.7 Agent Workflows
> [Document agent workflows.]
12.8 Guardrails
> [Describe how incorrect model outputs are detected and controlled.]
12.9 Human-in-the-Loop
> [Document operations requiring human approval.]
12.10 AI Evaluation
> [Describe how AI quality is evaluated.]
12.11 AI Cost Analysis
> [Track token usage, requests, and estimated cost.]
---
13. Security
13.1 Threat Model
> [Identify important threats.]
13.2 Authentication
> [Security implementation.]
13.3 Authorization
> [Security implementation.]
13.4 Tenant Isolation
> [Security guarantees.]
13.5 Data Protection
> [Encryption, secrets, sensitive information, etc.]
13.6 API Security
> [Rate limiting, input validation, CORS, etc.]
13.7 AI Security
> [Prompt injection, data leakage, tool abuse, etc.]
13.8 Security Testing
> [Security tests and findings.]
---
14. Testing
14.1 Testing Strategy
> [Describe the overall testing philosophy.]
14.2 Unit Tests
> [Scope and examples.]
14.3 Integration Tests
> [Scope and examples.]
14.4 End-to-End Tests
> [Scope and examples.]
14.5 Load Testing
> [Describe load testing methodology and results.]
14.6 AI Evaluation
> [Describe AI evaluation methodology.]
---
15. Infrastructure & Deployment
15.1 Deployment Architecture
> [Describe where and how the system runs.]
15.2 Server
Component	Specification
CPU	[Specification]
RAM	[Specification]
Storage	[Specification]
OS	[Specification]
Network	[Specification]
15.3 Containerization
> [Describe Docker configuration.]
15.4 Reverse Proxy
> [Describe Nginx or alternative configuration.]
15.5 HTTPS
> [Describe TLS/HTTPS configuration.]
15.6 CI/CD
> [Describe the deployment pipeline.]
15.7 Backups
> [Describe backup frequency, retention, storage, and restoration process.]
15.8 Monitoring
> [Describe monitoring and alerting.]
15.9 Logging
> [Describe logging strategy.]
15.10 Disaster Recovery
> [Describe recovery strategy.]
---
16. Performance & Scalability
16.1 Performance Requirements
> [Define measurable performance requirements.]
16.2 Baseline
> [Record initial measurements.]
16.3 Benchmarks
Experiment	Metric	Result
[Experiment]	[Metric]	[Result]
[Experiment]	[Metric]	[Result]
16.4 Bottlenecks
> [Document identified bottlenecks.]
16.5 Optimization
> [Document optimizations and their measured effects.]
16.6 Scaling Strategy
> [Describe vertical and horizontal scaling strategies.]
---
17. Scrum Development
17.1 Product Backlog
> [Link to backlog.]
17.2 Sprint 0 — Foundation
Goal: [Goal]
Dates: [Start] → [End]
Objectives
[Objective]
[Objective]
Tasks
[Task]
[Task]
Deliverables
[Deliverable]
Technical Decisions
[Decision]
Problems Encountered
[Problem]
Lessons Learned
[Lesson]
---
17.3 Sprint 1 — [Name]
Goal: [Goal]
Dates: [Start] → [End]
Objectives
[Objective]
Tasks
[Task]
Deliverables
[Deliverable]
Technical Decisions
[Decision]
Problems Encountered
[Problem]
Lessons Learned
[Lesson]
---
17.4 Sprint 2 — [Name]
Goal: [Goal]
Dates: [Start] → [End]
Objectives
[Objective]
Tasks
[Task]
Deliverables
[Deliverable]
Technical Decisions
[Decision]
Problems Encountered
[Problem]
Lessons Learned
[Lesson]
---
17.5 Sprint 3 — [Name]
Goal: [Goal]
Dates: [Start] → [End]
Objectives
[Objective]
Tasks
[Task]
Deliverables
[Deliverable]
Technical Decisions
[Decision]
Problems Encountered
[Problem]
Lessons Learned
[Lesson]
---
17.6 Sprint 4 — MVP
Goal: [MVP Goal]
Dates: [Start] → [End]
MVP Scope
[Feature]
[Feature]
[Feature]
Tasks
[Task]
Deliverables
[Deliverable]
Acceptance Criteria
[Criterion]
Problems Encountered
[Problem]
Lessons Learned
[Lesson]
---
18. Technical Experiments
Technical experiments are used to investigate engineering questions and validate architectural decisions.
EXP-001 — [Experiment Name]
Question
> [What are you trying to learn?]
Hypothesis
> [What do you expect to happen?]
Method
> [How will the experiment be performed?]
Results
> [Measured results.]
Conclusion
> [What was learned?]
Impact
> [Did the experiment change the system or architecture?]
---
19. Engineering Lessons
19.1 What Went Well
[Lesson]
[Lesson]
19.2 What Went Wrong
[Problem]
[Problem]
19.3 Mistakes
> [Document important mistakes and what you would do differently.]
19.4 Technical Lessons
> [Document important technical knowledge acquired.]
19.5 Architectural Lessons
> [Document important architectural lessons.]
---
20. Product Validation
20.1 Customer Interviews
> [Document interviews and findings.]
20.2 User Feedback
> [Document feedback.]
20.3 MVP Validation
> [Describe whether the MVP solved the intended problem.]
20.4 Product Metrics
Metric	Target	Actual
[Metric]	[Target]	[Actual]
[Metric]	[Target]	[Actual]
---
21. Business & Financials
21.1 Pricing
> [Describe pricing model.]
21.2 Infrastructure Costs
> [Document monthly infrastructure costs.]
21.3 AI Costs
> [Document estimated AI cost per customer/order/conversation.]
21.4 Unit Economics
> [Document revenue and variable costs.]
21.5 Customer Acquisition
> [Document customer acquisition strategy.]
---
22. Roadmap
MVP
[Feature]
[Feature]
[Feature]
Post-MVP
[Feature]
[Feature]
[Feature]
Future
[Feature]
[Feature]
[Feature]
---
23. Changelog
Version	Date	Changes
v0.1	[Date]	[Changes]
v0.2	[Date]	[Changes]
---
24. Glossary
Term	Definition
[Term]	[Definition]
[Term]	[Definition]
---
25. References
Technical References
[Book / Documentation / Paper]
[Book / Documentation / Paper]
Business References
[Source]
