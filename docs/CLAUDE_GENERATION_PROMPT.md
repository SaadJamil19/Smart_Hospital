# Prompt to Give Claude

Use this prompt after uploading or pasting `CLAUDE_PROJECT_EXPLANATION.md`.

```text
You are an expert Software Engineering documentation writer. I am submitting a university Software Engineering course project. My teacher's project requirement says the project must include:

1. Working project
2. Code repository
3. Clear demonstration of optimization/design technique
4. SRS report in IEEE format

I have given you a detailed project explanation file for my project named "Smart Hospital System". Analyze that file carefully and create TWO complete deliverables according to my actual project.

Important:
- Do not write generic content.
- Everything must match the Smart Hospital System described in the file.
- The documents must sound formal and suitable for university final submission.
- The technical focus must be "Backend Performance Optimization using Database Indexing and Query Benchmarking".
- Also mention MVC architecture, middleware pattern, provider pattern, protected route pattern, and database transaction handling where relevant.
- The SRS must follow IEEE-style format and must be detailed.
- Include UML diagrams in text form using Mermaid syntax.
- Include performance comparison/validation sections. If exact measured values are not available, create clearly labeled sample benchmark tables and explain that values should be replaced by actual measured results after running the benchmark.
- Include testing strategy and test cases.
- Include assumptions, constraints, limitations, and future enhancements.
- Keep the writing polished and teacher-friendly.

Deliverable 1:
Create a document titled:
"Clear Demonstration of Optimization Technique: Backend Performance Optimization using Database Indexing in Smart Hospital System"

This document must include:
- Abstract
- Problem definition
- Why optimization is needed in this project
- Existing bottlenecks in appointment booking, doctor dashboard, patient dashboard, admin appointments, lab tests, and billing
- Selected optimization technique
- Target database tables
- Proposed indexes
- Before optimization query behavior
- After optimization query behavior
- Benchmark methodology
- Dataset size for benchmark
- Endpoints tested
- Performance comparison table
- Improvement percentage formula
- MySQL EXPLAIN validation method
- Architecture/design patterns used
- Result discussion
- Conclusion
- Future improvements

Deliverable 2:
Create a full IEEE-style SRS document titled:
"Software Requirements Specification for Smart Hospital System"

The SRS must include these sections:

1. Introduction
   1.1 Purpose
   1.2 Scope
   1.3 Definitions, Acronyms, and Abbreviations
   1.4 References
   1.5 Overview

2. Overall Description
   2.1 Product Perspective
   2.2 Product Functions
   2.3 User Classes and Characteristics
   2.4 Operating Environment
   2.5 Design and Implementation Constraints
   2.6 User Documentation
   2.7 Assumptions and Dependencies

3. Specific Requirements
   3.1 External Interface Requirements
   3.2 Functional Requirements
   3.3 Non-Functional Requirements
   3.4 Security Requirements
   3.5 Performance Requirements
   3.6 Database Requirements
   3.7 Software Quality Attributes

4. System Architecture and Design
   4.1 Architecture Overview
   4.2 MVC Architecture
   4.3 Middleware Pattern
   4.4 Frontend Component Architecture
   4.5 Authentication and Authorization Design
   4.6 Database Transaction Handling

5. UML/System Models
   Include Mermaid diagrams for:
   - Use Case Diagram
   - Class Diagram
   - Sequence Diagram for Login
   - Sequence Diagram for Patient Appointment Booking
   - Sequence Diagram for Doctor Prescription and Billing
   - Activity Diagram for Appointment Booking
   - Deployment Diagram

6. Optimization and Validation
   - Explain database indexing optimization
   - Explain benchmark plan
   - Include performance comparison table
   - Include validation method

7. Testing
   - Unit testing plan
   - Integration testing plan
   - API testing plan
   - UI testing plan
   - Security testing
   - Performance testing
   - Role-based test cases
   - Include a test case table

8. Appendices
   - API endpoint summary
   - Database schema summary
   - Glossary
   - Future enhancements

Make the SRS very strong and detailed because it carries marks. Use clear headings, tables, requirement IDs such as FR-01, NFR-01, SEC-01, PERF-01, and test case IDs such as TC-01. Explain the full project flow for Admin, Doctor, and Patient.

Before writing the final answer, first briefly state your understanding of the project and the selected technical focus, then generate both documents completely.
```

