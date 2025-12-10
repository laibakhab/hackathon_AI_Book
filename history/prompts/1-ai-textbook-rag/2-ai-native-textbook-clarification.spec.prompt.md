---
id: 2
title: AI-Native Textbook Clarification
stage: spec
date: 2025-12-04
surface: agent
model: claude-sonnet-4-5-20250929
feature: 1-ai-textbook-rag
branch: 1-ai-textbook-rag
user: claude-code
command: /sp.clarify
labels: ["clarification", "specification"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
- specs/1-ai-textbook-rag/clarification.md
tests:
null
---

## Prompt

```

Project Name:
Physical AI & Humanoid Robotics — Essentials

Purpose:
Clarify all ambiguous, missing, or potentially confusing areas of the project before final implementation.

This clarification must ensure that:
- There is ZERO confusion in scope
- No hidden assumptions exist
- No design or technical conflicts remain
- All stakeholders (students, developers, contributors) understand the project clearly

Context:
This project is an AI-Native textbook built using:
- Docusaurus (Frontend)
- FastAPI (Backend)
- Qdrant (Vector DB)
- Neon (PostgreSQL)
- Free-tier only architecture
- Lightweight RAG chatbot
- 6-chapter Physical AI & Humanoid Robotics curriculum

--------------------------------------------------

AREAS THAT MUST BE CLARIFIED:

1. Target Audience
   - Student level (Beginner / Intermediate)
   - Technical background required
   - Programming prerequisites (if any)

2. Content Depth
   - How deep each chapter should go
   - Theory vs Hands-on balance
   - Math level allowed (Basic / None)

3. RAG Chatbot Boundaries
   - What the chatbot CAN answer
   - What the chatbot CANNOT answer
   - How to handle unknown questions

4. Data Sources
   - Confirm ONLY textbook markdown is used
   - Confirm zero internet access

5. Free-Tier Limits
   - Expected user load
   - Query limits (if any)
   - Storage constraints

6. Urdu Translation Scope
   - Full book or selected chapters
   - Manual vs AI translation

7. Personalization System
   - What data is stored
   - What is NOT stored
   - Guest vs logged-in users

8. Open-Source Rules
   - What parts are open-source
   - What parts are restricted
   - Contribution acceptance rules

9. Capstone Definition
   - What exactly counts as a “Capstone”
   - Required output
   - Evaluation method

10. Sustainability & Maintenance
    - Who maintains the project
    - Update frequency
    - Long-term roadmap expectations

--------------------------------------------------

OUTPUT REQUIRED:

Generate a CLEAR, STRUCTURED CLARIFICATION DOCUMENT that includes:

1. Resolved Assumptions List
2. Explicit In-Scope Features
3. Explicit Out-of-Scope Features
4. Confirmed Technical Boundaries
5. Confirmed Academic Boundaries
6. RAG System Hard Limits
7. User Data Handling Clarification
8. Translation & Localization Clarification
9. Contribution & Ownership Clarification
10. Final Locked Project Definition

--------------------------------------------------

FORMATTING RULES:

- Professional documentation tone
- No vague statements
- No filler content
- Every point must be clear and testable
- Use bullet points
- Numbered sections only

FINAL STATEMENT (MUST INCLUDE):
“This clarification document locks the final scope and prevents any future ambiguity unless officially amended.”

Output:
Full clarification document, ready for documentation & GitHub repository.
```

## Response snapshot

Generated a detailed clarification document for the "Physical AI & Humanoid Robotics — Essentials" project, addressing ambiguities in target audience, content depth, free-tier limits, Capstone definition, and sustainability. The document explicitly defines project scope, technical and academic boundaries, RAG system limits, user data handling, translation policies, and contribution rules, ensuring zero confusion for implementation. The document is available at `specs/1-ai-textbook-rag/clarification.md`.

## Outcome

- ✅ Impact: All specified ambiguous areas of the project have been clarified and documented.
- 🧪 Tests: No automated tests run as part of clarification generation.
- 📁 Files: specs/1-ai-textbook-rag/clarification.md
- 🔁 Next prompts: The next step is `/sp.plan` to begin architectural design.
- 🧠 Reflection: The clarification process was successful in defining previously ambiguous areas. The lack of `pwsh` script required manual determination of feature paths.

## Evaluation notes (flywheel)

- Failure modes observed: `pwsh` command not found, leading to manual determination of feature directory and spec file, and manual PHR generation.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure `pwsh` is available in the environment or provide a Bash equivalent script for prerequisite checks.
